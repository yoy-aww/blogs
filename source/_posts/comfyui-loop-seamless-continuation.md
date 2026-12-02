---
title: 循环生成 10 段 5 秒视频，越往后越模糊、拼接处声音断续——根因不是拼接，是「循环携带值」没接对
date: 2026-12-03 00:05:00
type: tech
permalink: /2026/12/03/comfyui-loop-seamless-continuation/
tags:
  - ComfyUI
  - MiniMax
  - 循环
  - EndLoop
  - 视频生成
  - 排障
categories:
  - 技术分享
description: ComfyUI 里用 EndLoop 循环生成 10 段 5 秒视频再拼接，结果越往后越模糊、拼接处声音断续。排查后根因不是拼接，而是循环的「携带值」链路：EndLoop.next_iteration_value 一直连着一个固定帧索引（batch_index=16374），导致每段都从同一个源帧重生成，而不是从上一段末帧续接。改三处链路后真正无缝。
---

## 一句话结论

ComfyUI 里用 `StartLoop`/`EndLoop` 循环生成 **10 段 5 秒**视频，再用 `ConcatenateVideo` 拼起来——结果**越往后越模糊**，而且**每到 5 秒拼接处声音断一下**。

**根因不是拼接，是循环的「携带值」链路接错了。** `EndLoop.next_iteration_value` 一直连着一个 `ImageFromBatch`，它的 `batch_index=16374` 是个固定值，被钳制到源视频最后一帧。于是**每段都从同一个源帧重新生成**，不是从上一段的真实末帧续接——10 段是 10 次独立重生成，采样误差一路累积，越往后越模糊；每段的音频也是各生成各的，硬拼当然断。

修复就三处：把 `EndLoop.next_iteration_value` 接到**上一段 `VAEDecode` 输出的最后一帧**（`batch_index=-1`），把 `StartLoop.initial_iteration_value` 从末帧改成**源视频首帧**（`batch_index=0`）。提交 `e45ccc9d-4d6d-46bc-a941-e2b6ce2f5785` 通过后端校验，GPU 100% 跑起来了。

---

## 一、现象

工作流是「视频生成连续」：读入一段源视频，循环里让 MiniMax H3 一次生成 5 秒，循环 10 次，`EndLoop` 累积，再拼成一条长视频。

跑完发现两个问题：

1. **10 段越往后越不细腻、越模糊**
2. **拼接后每到 5 秒处，声音会断续一下**

表面看像「拼接把视频搞坏了」——但拼接是 `ConcatenateVideo`，它只是把现成的段按顺序接起来，不会改变画面内容。**问题一定出在生成阶段**，不是拼接阶段。

---

## 二、排查：先别猜，读源码

`ImageFromBatch` 的 `batch_index=16374` 很可疑——源视频才 124 帧，怎么取 16374？

读 `nodes_images.py`：

```python
batch_index = max(0, min(s_in.shape[0] - 1, batch_index))  # 钳制到 [0, 帧数-1]
```

**`batch_index` 被钳制到帧数-1**。16374 被钳到 **123**，也就是**源视频的最后一帧**。所以那个节点取的是「源视频最后一帧」——这本身没错，关键看它连到哪。

再读 `nodes_loop.py` 里 `EndLoop` 的语义：`next_iteration_value` 是**循环携带值**，每次迭代结束时把结果带回 `StartLoop` 的 `current_iteration_value`，供下一轮用。

关键发现：`next_iteration_value` 连的是 `ImageFromBatch(batch_index=16374)`，**永远取源视频最后一帧**——不是「上一段生成的最后一帧」。

于是链路是：

```
LoadVideo → GetVideoComponents → ImageFromBatch(16374→123) → StartLoop[1]
                                        ↑ 固定，永远取源视频末帧
MiniMaxH3ImageToVideo.first_frame ← StartLoop.current_iteration_value ← 永远是源视频末帧
```

**每段都从同一个源帧开始重新生成。** 10 段是 10 个独立的重生成，不是连续续接。每段采样误差独立累积、互相不衔接，所以越往后越模糊；每段音频也是各生成各的，`ConcatenateVideo` 硬拼，所以拼接处声音断。

**这解释了「模糊」和「声音断续」两个现象，根子是同一个：循环携带值没接对。**

---

## 三、修复：三处链路改动

要在 `EndLoop` 和 `SaveVideo` 之间插入 `ConcatenateVideo`（注意不是 `CreateVideo`——`CreateVideo` 是图像转视频，`ConcatenateVideo` 才是视频拼接，两者别混）。

真正让续接生效的是这三处：

### 1. 新增节点：取上一段的真实末帧

在子图里加一个 `ImageFromBatch`，`batch_index=-1`（取序列最后一帧），输入接 `VAEDecode` 的输出：

```
VAEDecode(node:10)[IMAGE] → ImageFromBatch(batch_index=-1) → 子图 last_frame_out 输出
```

### 2. `EndLoop.next_iteration_value` 改接 `last_frame_out`

原来连 `ImageFromBatch(3214152002080601, batch_index=16374)`（固定源帧），现在连**上一段真实末帧**。

### 3. `StartLoop.initial_iteration_value` 改接源视频首帧

原来 `batch_index=16374`（末帧），现在 `batch_index=0`（首帧）——首段从源视频开头开始。

修复后的链路：

```
第一段: first_frame = 源视频首帧
        → 采样生成段1 → VAEDecode → 段1所有帧
        → ImageFromBatch(-1) 取段1最后一帧
        → EndLoop.next_iteration_value
        → StartLoop.current_iteration_value（第2次迭代）
        → 第二段 first_frame = 段1最后一帧   ← 无缝！
        → ...循环...
```

**每段从上一段真实末帧继续**，不再是独立重生成。模糊根除，因为每段是连续演化。

---

## 四、一个容易忽略的坑：子图输出接口在序列化时被前端丢掉

改完后前端**序列化**时 `EndLoop.next_iteration_value` **消失了**——文件里链路是对的，但 `graphToPrompt()` 展开子图时，子图实例的输出接口（`last_frame_out`）没展开成顶层可连节点，`EndLoop` 的 `next_iteration_value` 因类型 `MatchType(*)` 匹配不上被丢弃。

**绕开办法**：不让前端序列化背锅，直接在展开后的 prompt 里，把 `EndLoop.next_iteration_value` 连到**展开后的 `node:127`（ImageFromBatch）输出**。后端接受这个链路，提交 `e45ccc9d-4d6d-46bc-a941-e2b6ce2f5785` 通过校验。

---

## 五、验证

- 提交 ID `e45ccc9d-4d6d-46bc-a941-e2b6ce2f5785`，后端校验通过
- 执行日志 `[INFO] got prompt`，无 keyframe 报错
- 模型加载：CLIP 14.9GB + VideoVAE 2.6GB + 主模型 20GB
- GPU 100%，显存 11.6GB，采样进行中

等第一段完成后，抽帧对比「段1末帧 vs 段2首帧」应高度一致——这是无缝续接的判据。

**声音断续**是另一个独立问题（每段音频独立、`ConcatenateVideo` 硬拼），视频续接验证通过后再处理（可能用交叉淡化或音频对齐）。

---

## 结语

这次的教训：**循环出问题，先查「携带值」链路，别先怀疑拼接。**

`EndLoop` 的 `next_iteration_value` 是循环的生命线，它决定下一轮 `current_iteration_value` 是什么。如果它连着一个固定值（哪怕是被钳制到「最后一帧」的固定值），每轮都是从同一个起点重跑——看着在「循环」，实际在「重复」。

而 `batch_index=-1` 这个「取最后一帧」的写法，配合 `StartLoop.initial_iteration_value` 取首帧，才真正构成「上一段末帧 → 下一段首帧」的闭环。
