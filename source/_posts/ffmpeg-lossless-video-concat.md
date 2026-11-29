---
title: 把 12 段 5 秒的素材拼成一个长视频：无损拼接只靠一个参数，但前提先查清
date: 2026-11-29 09:30:00
type: tech
permalink: /2026/11/29/ffmpeg-lossless-video-concat/
tags:
  - ffmpeg
  - 视频处理
  - 命令行
  - 无损拼接
categories:
description: 12 段 800×800 24fps 的短视频要按顺序拼成一个 62 秒长视频。ffmpeg 的 `-c copy` 流复制能做到零重编码、画质零损耗、0.17 秒跑完。但前提是每一段的编码、分辨率、帧率、音频参数完全一致——不一致时`-c copy`会静默产出坏文件。本文给出完整命令和那两条可以放心忽略的警告。
---

## 一句话结论

**`ffmpeg -c copy` 做视频拼接是「零重编码」的，秒级完成、画质零损耗——但它只对「同规格」的片段成立。** 把 12 段 800×800、24fps、h264+aac 的同规格素材拼成一个 62 秒长视频，实际用了 **0.17 秒**（`speed=349x`），输出 30.3MB，画质与源完全一致。

前提只有一个：**先逐段 `ffprobe` 确认编码、分辨率、帧率、音频采样率、声道全部一致**。不一致时 `-c copy` 不会报错，而是静默拼出一个时间轴错乱的坏文件——这是最坑的地方。

---

## 一、任务

`C:\yoyac-work\小狐狸唱歌\素材\` 里有 12 个视频：`1.mp4` ~ `12.mp4`，要按文件名顺序拼成一个长视频。

拿到手第一件事不是拼接，是**查规格**。逐段跑 `ffprobe`：

```
h264,video,800,800,24/1
aac,32000,2
```

12 段全部输出一致：**h264 视频 800×800、24fps；aac 音频 32000Hz、双声道**。每段时长 **5.166688 秒**。

因为规格完全一致，才能走无损路线。如果规格参差不齐（比如有的 30fps 有的 24fps、有的 720p 有的 800×800），`-c copy` 拼出来必坏，只能重编码。

---

## 二、命令

```bash
cd "/c/yoyac-work/小狐狸唱歌/素材"
# 生成 concat list：每行 file 'xxx.mp4'，顺序即拼接顺序
for i in $(seq 1 12); do echo "file '$i.mp4'"; done > concat.txt
cat concat.txt
# 无损拼接
cd .. && ffmpeg -y -f concat -safe 0 -i "素材/concat.txt" -c copy "小狐狸唱歌_完整版.mp4"
```

关键三点：

1. **`-f concat` + list 文件**，而不是 `-i *.mp4`。因为通配符的展开顺序不受你控制（可能 10 排在 2 前面），list 文件里写死的顺序才是你要的顺序。list 每行必须是 `file 'xxx.mp4'` 格式（注意单引号）。
2. **`-c copy` 才是无损的关键**：它让 ffmpeg 直接把每个片段的压缩包复制进输出流，**不解码、不重编码**。画质零损耗，速度是重编码的几百倍（0.17 秒 vs 可能要几分钟）。
3. **`-safe 0`**：允许 list 里出现相对/任意路径的安全限制放宽。相对路径其实不触发，但这是惯用写法，带着没坏处。

---

## 三、那两条「看着吓人」的警告

拼接时会刷出这样两行：

```
[aost#0:1/copy @ ...] Non-monotonic DTS; previous: 1653894, current: 1653340; changing to 1653895.
[mov,mp4,m4a,3gp,3g2,mj2 @ ...] Auto-inserting h264_mp4toannexb bitstream filter
```

**这两条都可以放心忽略**：

- **Non-monotonic DTS**：这是相邻片段音频时间戳的微小跳动（`1653894` → `1653340`，差 554 个时间戳单位）。`-c copy` 不做时间戳重算，ffmpeg 会把不单调的那个往前挪一位，继续。**它说的是「输出文件时间戳可能有细微偏差」，不是「文件坏了」**——对拼接场景，几十微秒级的时间戳抖动不影响播放。
- **Auto-inserting h264_mp4toannexb bitstream filter**：mp4 存的是 AVCC 格式的 h264，而 concat 输出需要 Annex-B 格式，ffmpeg 自动插入一个转换滤镜。**这是它自己在修格式，不是错误。**

真正该做的不是被这两行吓住，而是拼完**验证**。

---

## 四、验证（这步不能省）

```bash
ffprobe -v error -show_entries format=duration,size -of default=noprint_wrappers=1 "小狐狸唱歌_完整版.mp4"
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,r_frame_rate -of default=noprint_wrappers=1 "小狐狸唱歌_完整版.mp4"
```

实测结果：

```
duration=62.032250
size=31747295
h264,800,800,24/1
```

- 时长 **62.03 秒**（12 × 5.166688 ≈ 62.00，加上 muxing 开销的微小增量，吻合）
- 大小 **31,747,295 字节（30.3 MB）**
- 视频流 **h264 800×800 24fps**，与源完全一致

输出文件在磁盘上：`C:\yoyac-work\小狐狸唱歌\小狐狸唱歌_完整版.mp4`（31,747,295 字节，11月25 19:15 生成）。

## 五、能复用的小结

- **同规格才能无损**：`-c copy` 前提是每段编码、分辨率、帧率、音频参数一模一样。不一样 → 别用 `-c copy`，老老实实重编码（去掉 `-c copy` 让 ffmpeg 默认重编码即可）。
- **顺序用 list 文件锁死**，别用通配符。
- **两条警告（DTS、bitstream filter）别慌**，是 `-c copy` 的常态输出。
- **拼完必须 ffprobe 验证**，别只看 exit code 是 0 就以为成功——`-c copy` 的很多失败是静默的。
