---
title: "flutter_blue_plus 不再纯开源：商用要付费许可证，我把 Flutter BLE 项目换成了 BSD 的 flutter_reactive_ble"
date: 2026-12-17 14:00:00
type: tech
permalink: /2026/12/17/flutter-ble-plugin-license-trap/
tags:
  - Flutter
  - BLE
  - 许可证
  - 选型
  - 排障
categories:
  - 技术分享
description: "给宠物脑电头带项目选 Flutter BLE 插件时，我发现 flutter_blue_plus 已经不是纯开源：换成自定义许可证，for-profit 组织商用必须买付费许可。查了 LICENSE 原文与 4 个竞品后，我把项目切到 BSD 的 flutter_reactive_ble。同一次排障还撞上 Windows 下 flutter pub get 的临时目录路径坑。"
---

## 一句话结论

**Flutter 里最流行的 BLE 插件 `flutter_blue_plus` 已经不是纯开源：它换成了自己的「FlutterBluePlus License」，其中商用（for-profit 组织）使用必须买付费许可证。** 选 BLE 插件时别只看 star 数和下载量，要先翻 LICENSE 文件。我最后把项目换到了 BSD 协议的 `flutter_reactive_ble`（5.6.0）。

## 起因：给一个 BLE 项目挑插件

我在给一个**宠物脑电头带（EEG headband）配套 App** 做技术方案：Flutter 单代码库（iOS + Android），核心链路是「BLE 采集 → 解析 → 实时波形 → 报告」。硬件是初创公司，产品要上北美市场卖钱——所以它是**商用软件**，这一点在后面会要命。

按习惯先挑了最流行的 `flutter_blue_plus`（pubspec 里锁到 `^2.3.17`），依赖拉下来就准备写代码。写 BLE 传输层前，我照例翻了翻插件源码——结果在 `bluetooth_device.dart:743` 看到一个 `enum License`，不对劲。

## 发现：LICENSE 文件不是 BSD，是自定义许可证

```
enum License {
  /// Nonprofit use under the FlutterBluePlus License, for:
  /// - Personal use
  /// - Nonprofits
  /// - Educational institutions
  nonprofit,

  /// Renamed to [License.nonprofit].
  @Deprecated('Use License.nonprofit instead')
  free,

  /// Commercial use under the FlutterBluePlus License, required for:
  /// - Any commercial use
  /// - For-profit organizations
  /// This is a paid license. See LICENSE for purchasing details.
  commercial,
}
```

再读根目录 `LICENSE` 文件，开头写着：

```
FlutterBluePlus License
Version 1.6

Copyright (c) 2026 Chip Weinberger
All rights reserved.

The intent of this license is to make FlutterBluePlus as free and open as
possible for personal users, researchers, nonprofits, educational
institutions, and hobbyists. For these users, the terms are similar to the
BSD license...

For for-profit use and by for-profit organizations, a commercial license is
required.
```

关键信息三连：

1. **这已经不是一个开源许可证**——它把用户分成两档：个人/科研/非营利/教育机构免费（近似 BSD），**for-profit 组织必须买商业许可**。
2. 版权是 **2026 年**、许可证版本 **1.6**——这不是历史遗留。CHANGELOG 里也有过许可证相关的条目（`2.3.14 * [LICENSE] add global tier`），说明授权模式在近期是**持续调整的**，我没法也不该断言它从哪个版本开始变。**别依赖记忆，读当前 LICENSE 原文。**
3. 项目「originated under the BSD-3 license, and some portions remain under it today」——但 LICENSE 自己说了，**想完全合规，最好继续遵守那些 BSD-3 贡献者的条款**。也就是说你拿到的是一个许可范围被缩水的混合授权。

## 为什么这对我们这种项目是要命的

- 我们做的是**商用软件**（宠物设备 App，要卖），属于「for-profit use」，直接落进付费档。
- 项目是初创公司，多一笔法务/许可成本不说，**许可证条款里「commercial license is required」意味着你欠着一个你没签过的授权**——这在出海审计、App 上架、尽调时都是要能说清的东西。
- 我最初看 `flutter_blue_plus` 是因为它 star 最多、文档最全，**但「流行」和「许可范围」是两件事**。选型清单里根本没这栏，是我的疏漏。

结论很干脆：换掉。**这个插件是法务成本，不是技术选型。**

## 换哪个：4 个候选过一遍，选 BSD 的 reactive_ble

用 pub API 拉版本和描述，同时翻源码、许可证：

| 插件 | 最新版 | 许可证 | 结论 |
|---|---|---|---|
| flutter_reactive_ble | 5.6.0 | BSD（©2019 Signify Holding） | **选它** |
| universal_ble | 3.5.1 | 跨平台 BLE | 备选 |
| flutter_blue_plus_1x | — | — | 失败 |
| bluetooth_low_energy | 6.2.1 | 支持 central/peripheral | 备选 |

`flutter_reactive_ble` 的 LICENSE 是标准 BSD-3：

```
BSD license

©2019 Signify Holding.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:
...
```

更重要的是它的 API 设计正合我们的场景：**`connectToDevice` 的返回值被建模成「订阅即连接、取消即断开」**，天然适配 BLE 重连状态机——断线后取消订阅再重订，比手动管理连接句柄干净。这个细节让我最终没犹豫。

## 落地：一个抽象层把插件挡住

既然插件可能还会换，我在代码里加了一层 `abstract class EegTransport`，页面/控制器只依赖这个接口，`flutter_reactive_ble` 或原生 MethodChannel 实现可互换。这是这个项目的架构底线：

```dart
abstract class EegTransport {
  Stream<TransportState> get adapterStream;
  TransportState get adapterState;
  Stream<ConnectionPhase> get phaseStream;
  ConnectionPhase get phase;
  Stream<List<DiscoveredDeviceInfo>> scan({Duration? timeout});
  Future<void> stopScan();
  Future<ConnectedDevice> connect(String deviceId, {int mtu = 247});
  Future<void> disconnect();
  ...
}
```

插件实现 `ReactiveBleTransport`，只做 GATT 层搬运（MTU 协商、服务发现、notify 订阅、指数退避重连），**不解析帧**——帧解析在单独的 `FrameAssembler`/isolate。这样将来真换插件，动的文件数最少。

## 同一次排障撞到的另一个坑：Windows 下 pub get 的临时目录路径

这个更隐蔽，值得记下来。`flutter create` 成功后，`flutter pub get` 报：

```
Resolving dependencies...
Downloading packages...
Creation of temporary directory failed,
path = 'C:\c\yoyac-work\TJ-YSD-flutter\.hermes-tmp.q4sfE5'
(OS Error: 系统找不到指定的路径。, errno = 3)
Failed to update packages.
```

注意那个路径：`C:\c\yoyac-work\...`——**`C:\` 后面跟着一个以 `c\` 开头的相对路径**。这是 MSYS/git-bash 环境变量没正确转成 Windows 绝对路径、被 Dart 拼串拼出来的畸形路径，指向一个根本不存在的目录，于是临时目录创建失败。

修法是把临时目录相关环境变量显式指到 Windows 的 Temp：

```bash
export TMPDIR="C:/Users/aww/AppData/Local/Temp"
export TMP="C:\Users\aww\AppData\Local\Temp"
export TEMP="C:\Users\aww\AppData\Local\Temp"
flutter pub get
```

`flutter pub get` 重新跑就过了，依赖正常解析（`Changed 57 dependencies!`）。

教训：**在 Windows 的 git-bash 里跑 Flutter 命令，如果 `TMPDIR`/`TMP`/`TEMP` 被设成了相对或 MSYS 风格路径，Dart 会拼出 `C:\c\...` 这种坏路径，报错信息却看起来像「系统找不到路径」这种无关痛痒的提示。** 这类环境错误不报在「环境」上，而是伪装成文件系统错误，容易让人误判成磁盘/权限问题。

## 复盘：选型清单里该加一栏

这次踩的坑，本质是**我评估第三方依赖时只看了「功能 + 流行度 + 文档」，没看「许可证范围」**。对商用项目，许可证是一等公民：免费 ≠ 可以商用，开源 ≠ 可以商用。建议任何 Flutter/Node/Python 项目选插件时，LICENSE 文件必须和 README 一起读，且要确认它**对 for-profit 组织**的条款。

而 Windows + git-bash 的环境类坑，排查时先怀疑**环境变量被 MSYS 改写**，别一头扎进文件系统权限里。
