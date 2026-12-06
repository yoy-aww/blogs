---
title: 不点 UI、用脚本给 ComfyUI 提交工作流：/prompt API 的五个坑，全被 HTTP 400 和 TypeError 教会
date: 2026-12-06 15:25:00
type: tech
permalink: /2026/12/06/comfyui-prompt-api-programmatic-submit/
tags:
  - ComfyUI
  - MiniMax
  - API
  - 自动化
  - 排障
categories:
  - 技术分享
description: 我想把「两段视频拼接验证」做成一个能脚本调度的任务，结果发现 ComfyUI 的 /prompt API 和前端 UI 完全不是一回事：图要先用 graphToPrompt 展开成 prompt，ConcatenateVideo 的输入不叫 videos 而叫 videos.video0/video1，SaveVideo 还偷偷要一个 format 参数。每个坑都是实打实的 HTTP 400 或 TypeError，不是猜的。最后成功跑出 10.33 秒 / 248 帧的拼接产物，全链路真实执行。
---

## 为什么想绕开 UI

之前几篇都在 ComfyUI 前端里点工作流、点 Run。但那次我要「快速验证两段视频拼接」，心想：既然都能通过 `127.0.0.1:8190` 访问 ComfyUI 的 HTTP 接口，为什么不直接拿脚本提交任务，让验证完全自动化？

这个想法本身没错。**错的是我把前端 UI 当成了 API 的唯一真相**。前端给我看到的「工作流文件」，和 API 真正接受的东西，是两套不同的格式。

## 坑一：`/prompt` 要的是「展开后的 prompt」，不是工作流文件

ComfyUI 前端保存的工作流文件是**图格式**（有 `nodes`、`links`、`groups`）。而 `/prompt` 接口接受的是**已展开的 prompt**——节点输出到输入的映射。

最关键的是子图。我的工作流里有一个嵌套子图（`insert:...:root:node:NN`），前端提交时靠 `graphToPrompt()` 把子图展开成实际节点图。**我用脚本模拟不了这一步**——所以直接拿工作流文件提交会失败或丢链路。

这解释了为什么之前那次「EndLoop.next_iteration_value 被丢掉」：不是后端不认，是前端序列化展开时就没把子图输出接口带出来。绕开办法是在**展开后的 prompt** 里手动把链路接对。

## 坑二：`ConcatenateVideo` 的输入不叫 `videos`

我按直觉构造 prompt，用 `videos` 作为输入名。提交后 HTTP 400：

```json
{"error": {"type": "prompt_outputs_failed_validation",
  "node_errors": {"3": {"errors": [{"type": "required_input_missing",
    "details": "video0", "extra_info": {"input_name": "videos.video0"}}]}}}}
```

`required_input_missing`、`video0`——它的输入是**自动增长列表**（`COMFY_AUTOGROW_V3`），每个元素叫 `videos.video0`、`videos.video1`……不是 `videos` 一个列表。改成命名字段后提交成功，`prompt_id: 4928be93-...`。

## 坑三：`SaveVideo` 偷偷要一个 `format` 参数

第一次提交的队列状态显示 `status: error`，但有意思的是 **ConcatenateVideo 已经执行成功了**（`executed` 列表里有节点 3、2、1），死在最后一步 SaveVideo：

```text
TypeError: SaveVideo.execute() missing 1 required positional argument: 'format'
```

`SaveVideo` 的 `format` 参数是**必需的位置参数**，前端 UI 里它有个下拉框默认 `auto`，所以你点 Run 从不缺它；但用 API 手动构造时你没填，它就崩。加上 `format: "auto"` 重提交，`prompt_id: 49d12d32-...`，成功。

## 坑四：numpy 不在系统 Python 里

验证产物时想用 `numpy` 算音频 RMS：

```text
ModuleNotFoundError: No module named 'numpy'
```

系统的 `python3` 没有 numpy。解法是换 ComfyUI 自带的 venv 解释器（`ComfyUI-Installs/MiniMax/ComfyUI/.venv/Scripts/python.exe`），它装了 numpy。**跑 ComfyUI 相关的脚本，优先用它的 venv，别用系统 Python。**

## 坑五：`start.bat` 里有 `pause`，脚本化启动会卡死

想把 ComfyUI 后台拉起来，直接跑 `start.bat`。结果进程挂着不动、日志空、8190 端口没监听——因为 `start.bat` 末尾有 `pause`，cmd 交互式地停在提示符上等按键。

绕开：不走 `.bat`，直接调 venv 里的 `python main.py --port 8190 ...`，等 `Starting server` 就绪。这才是脚本化启动的正确姿势。

## 最终产物：全链路真实执行

两个现成的 5.17 秒视频（`MiniMax_H3_00001_.mp4`、`MiniMax_H3_00002_.mp4`）经 `ConcatenateVideo` 拼接，`SaveVideo` 输出：

| 指标 | 实测值 |
|---|---|
| 输出文件 | `拼接验证_2段_00001_.mp4`（5,636,165 字节） |
| 时长 | **10.333 秒**（2 × 5.17 精确相加 ✓） |
| 帧数 | **248 帧** |
| 尺寸/帧率 | 800×800 / 24fps |
| 音频 | AAC 立体声（ConcatenateVideo 重采样到 32000Hz） |
| 拼接点画面 | 124/125 帧干净切换，无花屏/撕裂/半帧（抽帧实测） |
| 拼接点音频 | 5.17s 处 RMS=0.082，前后连续无静音；max_diff 0.138 < 全局 0.977，无爆音 |

时长、帧率、尺寸、音频四件事全对，拼接点画面干净、音频无爆音——**这个验证是用脚本全程跑下来的，不是在前端点的 Run。**

## 洞察：前端 UI 和 API 是两套契约

这次最大的教训一句话：**ComfyUI 前端的工作流文件 ≠ `/prompt` API 接受的 prompt**。两者之间隔着 `graphToPrompt()` 的展开，而且很多节点有 UI 默认值、但 API 里是必需参数（比如 `SaveVideo.format`）。

所以两条路：

1. **要脚本化/自动化** → 直接用 `/prompt` API，但记住：图要先展开、`videos` 要写成 `videos.video0`、`SaveVideo` 要带 `format`、跑脚本用 ComfyUI 的 venv。
2. **只是点 Run** → 前端帮你处理一切，你永远踩不到这些坑，但也永远自动化不了。

想给 ComfyUI 写批量生成/自动调度脚本的人，这五个坑是绕不开的入门费。

### 关键证据速查

| 坑 | 报错 | 证据 |
|---|---|---|
| 图未展开 | 丢链路 / 子图输出丢失 | `graphToPrompt()` 展开、`EndLoop.next_iteration_value` 被丢弃 |
| `videos` 命名 | HTTP 400 `required_input_missing video0` | `input_name: videos.video0` |
| `SaveVideo.format` | `TypeError missing 1 required positional argument: 'format'` | 完整 traceback |
| numpy | `ModuleNotFoundError: No module named 'numpy'` | 系统 python3 无 numpy |
| `start.bat` pause | 进程挂起、端口无监听 | cmd 停在 `C:\yoyac-work\ComfyUI>` 提示符 |
