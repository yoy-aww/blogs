---
title: "Dart 的 RandomAccessFile 不允许并发写：单测全绿，真机一跑就每帧抛 FileSystemException"
date: 2026-12-20 01:00:00
type: tech
permalink: /2026/12/20/dart-randomaccessfile-concurrent-write-pending/
tags:
  - Dart
  - Flutter
  - 并发
  - 文件IO
  - 排障
categories:
  - 技术分享
description: "给宠物脑电头带 App 做原始帧落盘时，单元测试 8 个全过、桌面 perf 测试也全过，可装到模拟器上一开采集，logcat 每帧都刷 FileSystemException: An async operation is currently pending。根因：RandomAccessFile 不允许上一次异步写未完成时发起新写，而 BLE notify 是 50 帧/秒的并发流。解法是写队列 + 单消费者。"
---

## 一句话结论

**Dart 的 `RandomAccessFile` 不允许在上一笔异步写还没完成时发起新的写操作。** 一旦你在高频数据流里每帧 `await raf.writeFrom(...)`，就会在真机上每帧抛：

```
Unhandled Exception: FileSystemException: An async operation is currently pending
```

最阴的地方不是它难修，而是**它根本过不了你的单元测试**——你测的时候 `await` 了每一次写，永远不存在并发。只有真机 50 帧/秒地灌进来，bug 才现形。

## 场景：宠物脑电头带的原始帧落盘

这个项目是个 Flutter 宠物脑电头带 App：BLE 收脑电数据，500Hz × 2 通道，每 20ms 一帧，约 50 帧/秒。我要把**原始帧字节**（含 SYNC/CRC）落盘，这样崩溃后能原样回放、能在 PC 上离线分析。

一开始的写法很自然——每来一帧就写一次文件：

```dart
Future<void> write(EegFrame frame) async {
  final bytes = FrameEncoder.encodeEeg(frame);
  await _raf.writeFrom(bytes);   // 每帧一次异步写
}
```

`_raf` 是 `RandomAccessFile`。看起来没问题：帧小、写得快。

## 单测全绿，真机现形

我先写了 recorder 的单元测试：写 N 帧 → 回放 → 帧数一致、内容一致。**全过。** 又补了崩溃恢复（文件尾部截断）、重复 open 清空、close 后 write 是 no-op。**全过。** 桌面 perf 测试也全过。

直到装到模拟器上、点下「开始采集」，logcat 立刻被刷屏：

```
E/flutter ( 6885): [ERROR:flutter/runtime/dart_vm_initializer.cc(40)] Unhandled Exception: FileSystemException: An async operation is currently pending, path = '/data/user/0/com.ysd.pet_eeg/app_flutter/raw/1797493774404.eeg'
```

每帧一条。**500Hz 下日志每帧都在抛。**

## 为什么单测抓不到

根因是 `RandomAccessFile` 的并发约束：**同一时刻只允许一个未完成的异步写**。你在上一次写没结束时发起新的写，就抛 `An async operation is currently pending`。

关键在测试环境 vs 真机环境的事件节奏不同：

- **单元测试**：`await rec.write(f)` 逐个等。写完了才写下一帧，**永远没有并发**，所以 8 个测试全过，bug 被完美隐藏。
- **真机**：BLE notify 是并发流，`_onFrame` 每 20ms 被调用一次，根本不等你上一帧写完。`write()` 一旦是 `async`，多个未完成的写就叠在一起 → 每帧抛异常。

也就是说：**测试里你 `await` 了什么，就等于把「并发」这个真实条件从测试里拿掉了。** 你测的不是真机要跑的那条路径。

## 修法：写队列 + 单消费者

`write()` 改成**同步入队、立即返回**，内部只有一个协程串行消费队列——保证同一时刻只有一个 `RandomAccessFile` 写操作：

```dart
void write(EegFrame frame) => writeFrame(FrameEncoder.encodeEeg(frame));

void writeFrame(Uint8List frameBytes) {
  if (_raf == null || _closed) return;
  if (_queue.length >= maxQueue) {
    _queue.removeAt(0);   // 队列满：丢最老的帧，宁丢数据不 OOM
    framesDropped++;
  }
  _queue.add(frameBytes);
  if (!_pumping) {
    unawaited(_pump());   // 不 await，让调用方立即返回
  }
}

Future<void> _pump() async {
  _pumping = true;
  try {
    while (_queue.isNotEmpty && _raf != null && !_closed) {
      final bytes = _queue.removeAt(0);
      await _raf.writeFrom(bytes);
      ...
    }
  } catch (_) {
    _queue.clear();       // 磁盘满/权限错：不崩数据管道，如实计数
  } finally {
    _pumping = false;
  }
}
```

三个要点：

1. **调用方不 await**：`_onFrame` 里 `recorder?.write(f)` 立即返回，磁盘 IO 不阻塞 BLE 数据管道。
2. **单消费者**：`_pump()` 是唯一的写入口，串行消费，天然满足 `RandomAccessFile` 的并发约束。
3. **溢出丢弃**：队列到 `maxQueue` 上限时丢最老帧并计数（`framesDropped`），宁可丢数据也不能 OOM 或拖垮 UI。

`close()` 是唯一需要 `await` 的地方——「结束采集」时推流已停，等几百毫秒把积压写完是值得的。

## 验证：回归测试要用「不 await 连发」模拟真机

修复后我补了一个**专门针对这个 bug 的回归测试**，关键就是**模拟真实 BLE 节奏——连续灌 200 帧，中途完全不 await**：

```dart
test('高频连发不 await 不抛异常（并发写回归测试）', () async {
  final rec = SessionRecorder(flushEvery: 8);
  await rec.open(file);
  const total = 200;
  for (var i = 0; i < total; i++) {
    rec.write(makeFrame(i));   // 不 await，连发 200 帧
  }
  await rec.close();
  expect(rec.framesWritten, total);
  expect(rec.framesDropped, 0);
  // 回放验证内容完整、CRC 零错误
  ...
});
```

这个测试在旧代码上**必挂**（每帧都抛 pending），在新代码上过——它把「真机并发」这个条件搬进了测试里。

## 实测结果

修复后重新构建、安装、清 logcat，跑完整采集流程，再数日志里的异常：

```
=== 异常计数 ===
0
```

之前每帧一条的 `An async operation is currently pending`，**归零**。最终测试套件 **35 个全过**（比修复前多了 3 个并发回归测试），`flutter analyze` 0 issues。

## 这个坑的普适性

不止 Dart。任何「有并发约束的资源 + 异步 API + 高频生产流」的组合都是同一类雷区：`RandomAccessFile` 的写、SQLite 的单写连接、WebSocket 的发送……规律是：

1. **单元测试里 `await` 会掩盖并发 bug**——你把生产环境的真实并发条件给测没了。
2. **「测试全绿」不等于「真机没 bug」**，尤其是高频、无背压、有共享资源的状态。
3. 通用解法是**背压/队列 + 单消费者**：生产端同步入队立即返回，消费端串行化，溢出时明确策略（丢最老/报错/阻塞）。

一句话记住：**别在数据管道里 `await` 共享资源的写操作。** 要么串行化，要么队列化。
