---
title: "我用 tools:node=\"remove\" 删不掉权限，是因为它只认一模一样的元素类型"
date: 2026-12-21 10:30:00
type: tech
permalink: /2026/12/21/android-manifest-remove-permission-element-type-mismatch/
tags:
  - Android
  - Gradle
  - Manifest
  - BLE
  - 排障
categories:
  - 技术分享
description: "想在 release 包里移除一个第三方库偷偷注入的定位权限，写了 <uses-permission tools:node=\"remove\"> 却完全不生效——aapt2 一看权限还在。追到 manifest-merger blame 报告才发现：rxandroidble 用的是 <uses-permission-sdk-23> 这个不同元素类型，而 tools:node=\"remove\" 只匹配类型完全一样的节点。不是写法错了，是元素类型不匹配。"
---

## 一句话结论

Android 的 `tools:node="remove"` **只匹配和它自己一模一样的元素类型**。想删掉一个权限，必须用和实际注入方**相同的标签**来声明移除：

- 权限是以 `<uses-permission>` 形式进来的 → 用 `<uses-permission tools:node="remove">` 删。
- 权限是以 `<uses-permission-sdk-23>` 形式进来的 → **必须**用 `<uses-permission-sdk-23 tools:node="remove">` 删。

写成 `<uses-permission tools:node="remove">` 去删一个 `<uses-permission-sdk-23>`，**完全静默失效**——构建成功、退出码 0、APK 正常产出，只是权限还在。跟 Flutter 那个清空 `abiFilters` 的坑是同一类：**构建工具不报错，只默默给你一份错误的产物。**

## 场景：宠物脑电头带的上架包

这个项目是给宠物脑电头带（EEG headband）做的配套 App，Flutter 单代码库，要出 iOS / Android 双端包，产品面向北美商用。上架包要过 Play 审核，**权限清单**是关键一环。

我用的 BLE 插件是 `flutter_reactive_ble`（BSD 许可），它底层依赖 `com.polidea.rxandroidble2:rxandroidble:1.16.0`。我自己的 `AndroidManifest.xml` 里已经把 `BLUETOOTH_SCAN` 声明成 `neverForLocation`——这是 Play 审核认可「蓝牙扫描不用于定位」的标志，也是**不申请定位权限**的前提。

## 症状：`neverForLocation` 有了，定位权限却还在

先用 `aapt2` 看最终产物的权限清单：

```text
package: com.ysd.pet_eeg
uses-permission: name='android.permission.BLUETOOTH_SCAN' usesPermissionFlags='neverForLocation'
uses-permission: name='android.permission.BLUETOOTH_CONNECT'
uses-permission: name='android.permission.BLUETOOTH' maxSdkVersion='30'
uses-permission: name='android.permission.ACCESS_FINE_LOCATION' maxSdkVersion='30'
uses-permission-sdk-23: name='android.permission.ACCESS_COARSE_LOCATION'
uses-permission-sdk-23: name='android.permission.ACCESS_FINE_LOCATION'
```

两个问题：

1. 出现了 `ACCESS_COARSE_LOCATION`（大致位置）。**`neverForLocation` 声明 + 定位权限 = 自相矛盾**，审核员会质疑你「嘴上说不用定位，包体里却在申请」，这是北美合规里最容易被卡的点。
2. 它是以 **`uses-permission-sdk-23`** 这个特殊形式出现的，不是我写的普通 `uses-permission`。

先查是不是插件自己加的。读插件的 manifest：

```xml
<!-- reactive_ble_mobile-5.6.0/android/src/main/AndroidManifest.xml -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
```

插件本身**不加定位权限**。那是谁加的？看 Gradle 的 manifest merger blame 报告（`build/app/intermediates/manifest_merge_blame_file/.../manifest-merger-blame-release-report.txt`）：

```text
399:uses-permission-sdk-23#android.permission.ACCESS_COARSE_LOCATION
400-ADDED from [com.polidea.rxandroidble2:rxandroidble:1.16.0]
    .../transforms/.../rxandroidble-1.16.0/AndroidManifest.xml:18:5-88
```

源头找到了：**`rxandroidble:1.16.0` 的 aar 里，定位权限是以 `<uses-permission-sdk-23>` 声明的**。`uses-permission-sdk-23` 是 AGP 为了兼容旧 SDK 引入的中间产物：它会在合并时按 minSdk 决定是否降级成普通 `uses-permission`。

## 第一次修复：写错了元素类型，静默失效

直觉告诉我「移除权限 = 写 `<uses-permission tools:node="remove">`」。于是我在主 manifest 里加了：

```xml
<uses-permission
    android:name="android.permission.ACCESS_COARSE_LOCATION"
    tools:node="remove" />
```

重新构建，`aapt2` 一看——**权限还在**，还是 `uses-permission-sdk-23` 形式。构建全程无报错、退出码 0、APK 正常产出。

## 根因：`remove` 只匹配同类型节点

Gradle manifest merger 的 `tools:node="remove"` 是**按元素类型匹配**的。它不会「按 name 找到对应权限然后删掉」，而是「找到类型和 name 都匹配的节点，删掉它」。

实际注入方用的是 `<uses-permission-sdk-23>`，我声明移除用的是 `<uses-permission>`——**类型对不上，匹配不到，什么都不删**。这就像你想删一个 `<item>`，却写了一个 `<view>` 的移除指令，结构对不上。

中途我还试过两个更复杂的变体，都撞了别的墙：

- `<uses-permission-sdk-23 tools:node="removeAll">` → 报错：`removeAll` 不能带 `android:name`，它是「删光该类型」不是「删指定项」。
- `tools:node="remove"` + `tools:selector="com.polidea.rxandroidble2:rxandroidble"` → 报错：`tools:selector` 的合法值必须是当前工程的库列表，写坐标字符串它不认（`... is not a valid library identifier`）。而且即使认了，`uses-permission-sdk-23` 是 **aar 合并阶段**才出现的，`processMainManifest` 阶段还没有它，selector 也无从匹配。

绕了一圈，最干净的解法就是**用和注入方一样的元素类型**：

```xml
<!-- 必须写 uses-permission-sdk-23，写 uses-permission 不匹配 -->
<uses-permission-sdk-23
    android:name="android.permission.ACCESS_COARSE_LOCATION"
    tools:node="remove" />
<uses-permission-sdk-23
    android:name="android.permission.ACCESS_FINE_LOCATION"
    tools:node="remove" />
```

## 验证：aapt2 实测权限清单

重建后，最终权限（`aapt2 dump` 实测）：

```text
package: com.ysd.pet_eeg
uses-permission: name='android.permission.BLUETOOTH_SCAN' usesPermissionFlags='neverForLocation'
uses-permission: name='android.permission.BLUETOOTH_CONNECT'
uses-permission: name='android.permission.BLUETOOTH' maxSdkVersion='30'
uses-permission: name='android.permission.BLUETOOTH_ADMIN' maxSdkVersion='30'
uses-permission: name='android.permission.ACCESS_FINE_LOCATION' maxSdkVersion='30'
```

`COARSE_LOCATION` 和那个多余的 `uses-permission-sdk-23: ACCESS_FINE_LOCATION` 都没了。**现在 API 31+ 上不再申请任何定位权限**，只保留 BLE 权限，且都带 `neverForLocation` 标志。`flutter analyze` 0 issues，32 个测试全过，release 包 18.3MB。

## 这个坑的通用规律

**`tools:node="remove"` 要精确复刻你想删的节点类型。** 不只是权限——任何被第三方库以「包装标签」形式注入的 manifest 节点（`uses-permission-sdk-23`、`uses-feature-sdk-23` 这类）都会遇到：

1. 先看 **manifest-merger blame 报告**，确认是谁、以什么标签注入的——`build/app/intermediates/manifest_merge_blame_file/...` 或 `build/app/outputs/logs/manifest-merger-*-report.txt`，里面每行都标了来源坐标。
2. 移除指令用**和注入方相同的标签**，别凭直觉写普通标签。
3. 移除后**必须用 `aapt2 dump permissions` 或 `aapt dump badging` 实测最终产物**，不要只看构建退出码——这个坑全程无报错，唯一证据在产物里。
