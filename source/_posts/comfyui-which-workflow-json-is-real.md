---
title: 产物是今天 08:24 出来的，工作流文件却是昨天 12:24 的——我花 40 分钟才找到「真正跑的那一份」
date: 2026-12-07 18:15:00
type: tech
permalink: /2026/12/07/comfyui-which-workflow-json-is-real/
tags:
  - ComfyUI
  - MiniMax
  - 工作流
  - 排障
  - 方法论
categories:
  - 技术分享
description: 连续生成长视频修到收尾，我发现磁盘上的工作流 JSON 和我以为的配置对不上：磁盘那份 last_frame 还接着线、complete_audio 是 null，但产物音频已经是 44.1kHz 立体声。顺着查下去发现两件事——机器上同时存在 6 份同名工作流，而且 ComfyUI 根本没在运行。最终靠产物的音频流特征（不是文件时间戳）定位出真正跑过的那一份，它在前端自动保存目录里。
---

## 一句话结论

ComfyUI 的「工作流」有三层：**前端内存里的那份、前端自动保存的那份、你手动放的工作目录里的那份**。出问题时，**唯一可靠的判据是产物特征，不是任何一份文件**。这次我用产物的音频采样率（44100Hz）反推出真正跑过的配置，因为三份 JSON 里只有一份能解释这个结果——而它根本不在我平时编辑的那个目录。

## 现场：三份时间戳，产物卡在中间

排查从这句开始：产物是今天早上 08:24 出来的，但我手边那份工作流是昨天的。

```
output/video/
  MiniMax_H3_continue_00028_.mp4   34,549,395 字节   12-04 00:26
  MiniMax_H3_continue_00029_.mp4   17,681,023 字节   12-04 08:24

input/
  视频生成连续_run.json            123,448 字节      12-03 12:24
```

产物比工作流新一天。第一直觉是「运行过一次但没回存配置」——这个判断**方向对了，程度错了**。

## 第一层：磁盘那份工作流，配置和我预期的完全不符

我打开 `视频生成连续_run.json`（123,448 字节，12-03 12:24），按顶层节点解析链路，结果是：

```
子图节点 insert:693fa886...:root:node:105
  first_frame link = 4162140857669105   ← 来源 2950865798383872 (StartLoop)
  last_frame  link = 9005171827603471   ← 来源 3214152002080601
顶层节点里没有 LoadAudio
ConcatenateVideo.complete_audio  link = null
```

两个问题：

1. `last_frame` **还接着线**。我上一轮已经明确裁决过「首尾帧全不要」，这里居然还在。
2. 顶层没有 `LoadAudio` 节点，`complete_audio` 是 null——那 00028/00029 的连续音轨从哪来的？

## 第二层：更反直觉的是，ComfyUI 压根没在跑

要解释「产物比配置新」，我先去查进程，想看 ComfyUI 是不是在跑、内存里是不是有未保存的改动：

```
python.exe   16620   4,312 K
python.exe   10092   264,792 K
```

两个 python 进程，看起来像 ComfyUI 在服务。查命令行才发现：

```
CommandLine: C:\...\hermes\hermes-agent\venv\Scripts\python.exe -m hermes_cli.main serve ...   16620
CommandLine: C:\Users\aww\AppData\Roaming\uv\python\cpython-3.11...\python.exe ...           10092
```

**两个都是 Hermes 自己的进程，不是 ComfyUI。** 再查监听端口，8080 上只有一条到某个 IPv6 地址的 ESTABLISHED，没有任何端口在 LISTEN；最近的 ComfyUI 日志停在 11 月 26 日。

所以真实情况是：**ComfyUI 当时没在运行**。00028（00:26）和 00029（08:24）是凌晨和早上分别跑出来的，跑完进程就退了。这也解释了为什么「内存里的工作流」这个说法站不住——进程都不在了，没有内存。

结论要修正为：**跑 00028/00029 的配置，一定落在某个磁盘文件里，只是不在我编辑的那份。**

## 第三层：顺藤摸到真正的那一份

ComfyUI 前端有一个自动保存目录，我之前一直当它是备份、不往里看：

```
C:\yoyac-work\ComfyUI-Shared\user-comfyuiyoyac\default\workflows\
  视频生成连续.json   72,001 字节   12-04 07:07
```

**12-04 07:07**——正好落在 00028（00:26）和 00029（08:24）之间。解析它的链路：

```
  first_frame link = 4162140857669105   ← 仍然连着 StartLoop
  last_frame  link = None               ← 锚定确实已移除 ✓
  ConcatenateVideo.complete_audio  link = null
```

`last_frame = None` 对上了我的裁决。但 `complete_audio` 依然是 null，**仍然解释不了 44100Hz 的产物音频**。

## 最终判据：不看文件，看产物的音频流

既然两份文件都说不通，我就不再看文件了，直接查产物的音频流：

```
00029:  sample_rate=44100  channels=2  channel_layout=stereo  bit_rate=128806
00028:  sample_rate=44100  channels=2  channel_layout=stereo  bit_rate=128806
video:  800x800  24/1 fps  duration=51.659s
```

`concatenate_video` 自己不会造出连续音轨，`complete_audio` 才是连续音轨的来源。Music3 生成的源音频 `music3_50s.wav` 就是 44.1kHz 立体声——**所以 00028/00029 跑的时候，`complete_audio` 是接了 LoadAudio 的**，只是那次运行结束后，改动没落回磁盘。

到这里三件事对上了：`last_frame = None`（在 07:07 那份里）、`first_frame` 续接（防段边界跳变）、`complete_audio` 生效（44100Hz 立体声）。**磁盘上没有任何一份 JSON 完整记录这个状态**，配置只存在于「运行过一次」这个事实里。

## 顺带一个坑：抽帧验证时 `/tmp` 是假路径

想抽帧核对 00029 有没有末尾退化，第一次抽帧直接失败：

```
[image2 @ 000001dec6082c80] Could not open file : /tmp/frames29/f_01.png
[vost#0:0/png @ 000001dec685fc0] Error submitting a packet to the muxer: No such file or directory
```

`/tmp` 在 git-bash 里是虚拟出来的，而 ffmpeg 是原生 Windows 程序，它看到的不是同一个 `/tmp`。换成 Windows 原生路径后立刻成功，抽出了 f_01～f_06。

**在 Windows 上用 bash 调原生程序，凡是要读写文件的临时路径都用 `$LOCALAPPDATA/Temp`，别用 `/tmp`。**

## 方法论：机器上有 6 份同名工作流，怎么定优先级

这次翻出来的全部副本，一起列出来才算看清现场：

```
input/
  视频生成连续_run.json           123,448   12-03 12:24   ← 我一直在编辑的
  视频生成连续_bak_lastframe2.json  123,415   12-03 12:24
  视频生成连续_bak_lastframe.json   123,208   12-03 12:20
  视频生成连续_bak_concat.json      120,520   12-02 22:38
  视频生成连续_原始备份.json         74,418   12-02 19:31
user-comfyuiyoyac/default/workflows/
  视频生成连续.json                72,001   12-04 07:07   ← 真正跑过的
```

六份文件、两天时间、三个目录。它们的大小、时间戳都不一致，**光看文件名和修改时间根本判不出哪份是「当前版本」**。

有效的判据排序是：

| 判据 | 可靠性 | 为什么 |
|---|---|---|
| 产物的编码特征（采样率、声道、码率、时长） | **最高** | 产物是执行的唯一结果，配置可以改、可以丢，产物不会撒谎 |
| 产物时间戳与文件时间戳的**夹逼关系** | 高 | 07:07 正好夹在 00:26 和 08:24 之间，指向性极强 |
| 前端自动保存目录 | 中 | 前端每次保存都会写这里，但它只保存「打开过」的工作流 |
| 自己手动的 `_bak` / `_run` 副本 | 低 | 这是我自己在维护的备份，不是 ComfyUI 的事实源 |
| 文件时间戳 | **不可靠** | 磁盘工作流 12-03 12:24 反而比 12-04 的产物旧，这是正常的，不是异常 |

最后一条是关键反直觉点：**产物比工作流文件新是常态**。ComfyUI 运行时不会回写工作流 JSON，所以「工作流文件的时间戳比产物旧」不代表工作流失效。反过来，如果你发现自己的配置和产物对不上，别去改时间戳更旧的那份——**去查自动保存目录，或者干脆从产物反推**。

## 收尾

这一轮的产出不是什么技术突破，是一句很枯燥但很贵的经验：

**改完配置去跑任务之前，先确认「你编辑的那份」和「会跑起来的那份」是不是同一个文件。**

我的 `input/` 目录是我自己手动维护的备份区，前端每次启动读的是 `user-comfyuiyoyac/default/workflows/` 下自动保存的那份。两者同名、同结构、不同内容，我花了 40 分钟才发现自己一直在改一份永远不会被执行的文件——幸好发现的方式是「产物和配置对不上」，而不是「又白跑了一次 40 分钟」。

建议现在就做的一件事：把你自己维护的那份目录**改名到前端永远读不到的地方**（比如 `workflows-archive/`），或者干脆删掉，只留前端自动保存那一份。留两份同名文件，早晚再出一次这种事。
