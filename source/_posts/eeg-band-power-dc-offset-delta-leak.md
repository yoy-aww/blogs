---
title: "EEG 频带能量一算全挤进 delta 带：直流偏置不逐窗去均值，Welch 法整个白算"
date: 2026-12-25 11:35:00
type: tech
permalink: /2026/12/25/eeg-band-power-dc-offset-delta-leak/
tags:
  - 信号处理
  - FFT
  - Welch
  - EEG
  - 频带能量
  - Dart
  - Flutter
---

给宠物脑电头带 App 写频带能量分析时，我踩了一个反直觉的坑，值得记下来。

## 我在算什么

`SpectralAnalyzer.analyze()` 把一段 EEG 采样算成五个频带（delta/theta/alpha/beta/gamma）的能量占比，前端拿它显示「放松指数」和「主导频带」。

我用的方法是 Welch 法：把整段信号切成重叠的小段，每段上 **Hann 窗 → FFT → 功率谱**，再把所有段的功率谱平均。比单次 FFT 稳，是教科书标准做法。

真正阴险的是下面这个细节。

## 坑：直流偏置把整个频谱压进 delta

EEG 信号不是零均值的。脑电头带的 ADC 采样会有几十到几百的直流偏置（baseline drift），叠加在 0.5–45Hz 的脑电上。如果你直接拿原始采样去加窗、做 FFT，**这个直流分量会通过窗函数的频谱泄漏，把能量几乎全灌进最低的 delta 带**。

我当时没细想，写完先跑了一遍测试，测试名就叫「直流分量不污染频带能量」：

```dart
test('直流分量不污染频带能量', () {
  final sig = Float32List(2000)..fillRange(0, 2000, 500);   // 500 的直流偏置
  for (var i = 0; i < 2000; i++) {
    sig[i] += math.sin(2 * math.pi * 20 * i / 500);          // 叠一个 20Hz 正弦
  }
  final bp = SpectralAnalyzer.analyze(sig, rateHz: 500);
  expect(bp.dominant, 'beta');                                // 20Hz 应该归 beta
});
```

信号明明是 20Hz（beta 带，13–30Hz），如果算法正常，主导频带必须是 `beta`。

但这段测试**差点写不出来**——我为了确认「到底要不要去均值、不去均值会怎样」，单独复现了一把。把 `spectral.dart` 里的 FFT 原样拷出来，用同样的分段参数（window=256、overlap 50%、rateHz=500、4 秒信号）跑两个版本：

```
df=1.953Hz
not demean: delta=1.000  theta=0.000  alpha=0.000  beta=0.000  gamma=0.000  -> dominant=delta
demean:    delta=0.000  theta=0.000  alpha=0.000  beta=1.000  gamma=0.000  -> dominant=beta
```

**不取均值，100% 能量判成 delta，主导频带彻底错；取了均值，beta 才是对的。**

## 为什么去均值就够了

窗函数是 Hann 窗，它的频谱在直流处有主瓣。如果信号本身带直流偏置，加窗后这个直流会沿主瓣泄漏到相邻的频点。FFT 的第 0 个 bin 是直流，我算频带时把 `kFrom = max(1, ...)` 排除了它——但泄漏出去的能量落在 bin 1、bin 2（在 1.95Hz 的 bin 宽度下，这两个都在 delta 带 0.5–4Hz 里）。于是 delta 拿到几乎全部能量。

修法就一行：**每段先减该段的均值，再乘窗、做 FFT**。在 `spectral.dart` 里就是：

```dart
var mean = 0.0;
for (var i = 0; i < n; i++) mean += signal[start + i];
mean /= n;
for (var i = 0; i < n; i++) {
  re[i] = (signal[start + i] - mean) * hann[i];
}
```

注意是**逐段去均值**，不是整段信号去一次均值——Welch 法每段独立做，均值也要每段算。这个区别对有漂移的长信号很关键：整段去一次均值，只对齐了全局基线，段内残留的漂移照样漏进低频。

## 顺带两个值得记的小点

1. **数据太短要返回空而不是崩溃**：`signal.length < n`（一个窗的长度）时直接返回空结果，`dominant` 是 `'-'`，UI 层不用判空。测试「数据太短返回空结果而不崩溃」就是防这个。EEG 是从 BLE 流式进来的，刚连接时数据必然不足，这里崩一次 UI 就白屏。

2. **放松指数只是展示，不是临床指标**：`relaxationIndex = α / (α + β)`，注释里我特意写了「仅作展示，非临床指标」。宠物头带这种消费级设备，单通道、1000Hz、App 端算的频带，拿来当健康诊断是越界了——这点边界要写在代码里，不然三个月后自己都忘了当初为什么这么算。

## 一句话总结

频带能量分析最容易被忽略的不是 FFT 实现，而是**输入信号的均值**。直流偏置不处理，Welch 法算出来的主导频带能错到离谱（把 20Hz 判成 delta）。逐窗去均值，一行代码，能救回整条链路。

代码在 `C:\yoyac-work\TJ-YSD-flutter\lib\core\signal\spectral.dart`，测试在 `test\protocol_test.dart`。
