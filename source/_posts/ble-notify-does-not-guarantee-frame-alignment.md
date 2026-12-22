---
title: "BLE notify 不保证帧对齐：一帧 258B、MTU 244B，我的帧解析器必须按字节流写"
date: 2026-12-22 13:30:00
type: tech
permalink: /2026/12/22/ble-notify-does-not-guarantee-frame-alignment/
tags:
  - BLE
  - 蓝牙
  - Flutter
  - 协议解析
  - CRC
  - Dart
categories:
  - 技术分享
description: "做宠物脑电头带 App 的 BLE 帧协议时发现：BLE notify 根本不保证帧对齐，一次 notify 可能只送到半帧，也可能一次塞进 1.5 帧。更要命的是 1000Hz 采样时一整帧 258B 超过了 244B 的 MTU，一帧必须拆两次 notify。解析器只能按字节流写——跨块累积、任意边界重同步、CRC 坏帧只前进 1 字节、SEQ 跳号精确统计丢包。21 个协议测试全过，CRC 用标准向量 0x29B1 校验。"
---

## 一句话结论

**BLE 的 notify 是一个字节流，不是帧流。** 你不能假设「一次 notify = 一帧」，也不能假设「一帧能一次发完」。

我做宠物脑电头带（EEG headband）的配套 App 时，这条「常识」直接推翻了我第一版解析器的整个写法。真正能跑的解析器必须按**字节流 → 帧重组**来设计，而不是「收到一帧就处理一帧」。

---

## 两个必须先算清楚的数字

### 数字一：MTU 可能装不下你的一整帧

BLE notify 的可用载荷受 MTU 限制，实测按 **244B** 算（我 Mock 设备里写的是 `(mtu - 3).clamp(20, 244)`，即 241B）。

一帧的字节构成（v1 协议草案）：

```
SYNC(2) + VER(1) + TYPE(1) + SEQ(4) + LEN(2) + CRC(2) = 10 字节头 + 2 字节 CRC 尾
payload = 6(元数据) + samplesPerChannel × channelCount × 3B(int24)
```

拿 4 通道脑电算：

| 采样率 | 20ms 块点数 | payload | 整帧 | 能一次发完吗 |
|---|---|---|---|---|
| 250Hz | 5 | 6 + 5×4×3 = **66B** | **78B** | ✅ 单 notify 发完 |
| 1000Hz | 20 | 6 + 20×4×3 = **246B** | **258B** | ❌ **超 MTU，必须拆两次 notify** |

**这就是整个坑的根。** 同一个 App，采样率从 250Hz 升到 1000Hz，帧就从「单包能塞下」变成「必须分包」。如果你的解析器是「按帧读」的，它在 1000Hz 下必挂。

（这组数字是我在 `docs/02-技术方案与协议草案.md` 里手算的，Mock 设备后来按这个真实还原了场景。）

### 数字二：MTU 分包只是问题的一半

就算帧小于 MTU，**BLE 也不保证帧对齐**。三种真实情况都会发生：

1. 一帧被拆成多次 notify（上面 1000Hz 的场景）
2. 一次 notify 里含 **1.5 帧**（后一帧的头被塞进来）
3. 前面混进**垃圾字节**（同步错乱、断线重连的残留）

所以解析器的输入模型只有一个：**一串不知道边界在哪的字节**。

---

## 解析器必须按字节流写：四个核心动作

我最后写成的 `frame_assembler.dart` 就干四件事，全是针对上面三个场景：

### 1. 跨 chunk 累积，用可增长缓冲

```dart
void feed(List<int> chunk) {
  _append(chunk);   // 追加到内部字节缓冲
  _drain();        // 尽量榨出完整帧
}
```

内部 `_buf` 初始 4096，不够就倍增扩容。累积是核心——你不能在单次 `feed` 里就要求字节齐备。

### 2. 任意边界扫 SYNC 重同步

帧头是 `0xA5 0x5A`。解析时先在缓冲里找这个同步字：

```dart
// 丢弃当前字节，然后快进到下一个 0xA5
_r += 1;
stats.bytesDiscarded += 1;
var i = _r;
while (i < _w && _buf[i] != FrameSpec.sync0) { i++; }
```

注意这里是**快进**到下一个 `0xA5`，不是逐字节死扫——垃圾字节多的时候性能差很多。

### 3. CRC 校验失败只前进 1 字节，不整帧丢弃

这是我踩过最阴的一个设计错误。**第一版的直觉是「CRC 不对就丢掉这一帧」**——这在真机上会连环丢帧。

CRC 校验覆盖 `VER..PAYLOAD`，用 CRC-16/CCITT-FALSE（poly `0x1021`，init `0xFFFF`）。校验失败时：

```dart
if (expect != actual) {
  _r += 1;          // 只前进 1 字节
  stats.crcErrors += 1;
  stats.resyncs += 1;
  continue;         // 保留后续可能的真帧
}
```

**为什么只前进 1 字节？** 因为「当前对齐位置不是真帧头」是唯一确定的事实，而「真帧头在 1 字节之后」是合理的。整帧丢弃会把帧后面紧跟着的好帧一起埋掉。

这一点我专门写了测试验证：

```dart
test('CRC 坏帧后紧跟好帧，不连环丢', () {
  final bad  = FrameEncoder.encodeEeg(makeFrame(5));
  bad[20] ^= 0xFF;                        // 破坏 payload
  final good = FrameEncoder.encodeEeg(makeFrame(6));
  final seqs = <int>[];
  final asm = FrameAssembler(onEeg: (x) => seqs.add(x.seq));
  asm.feed(Uint8List.fromList([...bad, ...good]));
  expect(seqs, [6]);                       // 坏帧被跳过，好帧活着
});
```

### 4. SEQ 跳号 → 精确统计丢包，绝不静默填补

脑电数据是时序数据，**丢了一个点就是丢了一个点**。我拒绝在 App 端插值填补——那是把假数据当真数据卖。

```dart
if (_lastSeq >= 0) {
  if (seq > _lastSeq + 1) {
    stats.seqGaps += 1;
    stats.samplesMissing += (seq - _lastSeq - 1) * samples;
  }
}
```

跳号测试直接量化了丢包：喂 SEQ 10 和 SEQ 13（丢 11、12），`samplesMissing` 精确报出 **20**（2 帧 × 10 点）。丢包数是统计出来的，不是猜的。

---

## CRC 用标准测试向量，不自己编

CRC 实现对不对，不能靠「跑通了」。用标准向量：

```dart
test('标准测试向量 "123456789" = 0x29B1', () {
  expect(Crc16.compute('123456789'.codeUnits), 0x29B1);
});
```

`"123456789"` 是 CRC-16/CCITT-FALSE 的官方校验串。算出来是 `0x29B1` 才算对。我用的查表法预计算 256 项，单帧 80~258 字节时开销可忽略，而且无临时分配。

---

## 21 个协议测试，全过

`test/protocol_test.dart` 里 21 个测试，覆盖整条链路。关键的几个：

| 测试 | 验什么 |
|---|---|
| 标准向量 `"123456789"` = `0x29B1` | CRC 实现正确 |
| 空数据 = `0xFFFF` | 初值正确 |
| encode → assemble 往返一致 | 编解码对称 |
| **一帧拆多个 chunk（MTU 分包）仍能重组** | 1000Hz 场景 |
| **chunk 边界跨帧（1.5 帧）正确** | 边界切在帧中间 |
| **前面有垃圾字节时能重同步** | 垃圾字节容忍 |
| **CRC 坏帧后紧跟好帧，不连环丢** | 最阴的那个设计点 |
| SEQ 跳号被识别为丢包 | 丢包可量化 |
| Mock 传输端到端 | 连接→推流→帧到环形缓冲 |

分包重组那个测试故意按 7 字节切块，把一帧硬切成好几段再喂进去，最后断言 `framesOk == 1`：

```dart
test('一帧拆成多个 chunk（MTU 分包）仍能重组', () {
  final bytes = FrameEncoder.encodeEeg(makeFrame(1));
  EegFrame? got;
  final asm = FrameAssembler(onEeg: (x) => got = x);
  for (var i = 0; i < bytes.length; i += 7) {
    asm.feed(bytes.sublist(i, math.min(i + 7, bytes.length)));
  }
  expect(got?.seq, 1);
  expect(asm.stats.framesOk, 1);
});
```

---

## 插件只做搬运，不解析帧

架构上我刻意把 **GATT 层**和**帧解析**分开：

```
ReactiveBleTransport  →  只做 MTU 协商、服务发现、notify 订阅、指数退避重连
FrameAssembler        →  字节流 → 帧（独立，跑在 isolate）
```

插件不解析帧。这样将来真换插件（`flutter_blue_plus` 有付费许可，我选了 BSD 的 `flutter_reactive_ble`），动的文件数最少。帧协议是业务资产，不该绑死在一个插件上。

---

## 一句话带走

**BLE 给你的是一根字节水管，不是一摞信。** 帧边界在协议里，不在 notify 里。

写解析器前先问自己三个问题：一帧会不会超过 MTU？一次 notify 会不会含 1.5 帧？CRC 错了你打算丢多少字节？

第三个问题答错，你的 App 在真机上会连环丢帧，而单元测试一个都不会挂——因为单测里你是自己切块喂的，永远不会遇到真机的分包。

> 相关：BLE 插件选型踩的付费许可坑见《flutter_blue_plus 不再纯开源》，原始帧落盘的并发写坑见《Dart 的 RandomAccessFile 不允许并发写》。
