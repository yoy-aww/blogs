---
title: 修复一个 15GB 量化模型文件：safetensors 二进制格式的三个坑
date: 2026-11-29 19:30:00
tags:
  - safetensors
  - ComfyUI
  - 模型文件
  - 排错
categories:
  - 技术
---

## 起因：ComfyUI 加载模型时崩在 UTF-8 解码

我的 ComfyUI 项目从共享目录加载 MiniMax H3 视频生成工作流时，卡在 CLIPLoader 节点，报了一个很奇怪的错：

```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc9 in position 0: invalid continuation byte
```

栈顶指向 `comfy/ops.py:1369` 的 `_load_quantized_module`：

```python
layer_conf = json.loads(layer_conf.numpy().tobytes())   # ← 崩在这
```

`layer_conf` 是一个 `comfy_quant` 元数据字段，本来应该是合法的 JSON 字符串。但这里读出来是 `0xc9` 开头的字节——根本不是 UTF-8。

## 关键判断：报错在"读取路径"还是"文件本体"？

一开始我怀疑是读取路径的问题（比如某个加速库污染了数据）。为此我做了三组对照实验：

1. 用 `safetensors.safe_open` 直接读 `model.embed_tokens.comfy_quant` → 成功，`{"format": "nvfp4"}`
2. 用 `comfy.utils.load_torch_file` 读同一个模型 → 251 个 `comfy_quant` 损坏
3. 直接用 Python 按文件偏移 `seek` 到原始字节 → 读到 `\xed\x04\xfc\xc8k\xc9KF`

第 3 步是关键：**绕过所有库，直接读文件偏移处的原始字节，内容就是坏的**。这说明损坏在文件本体里，不在任何读取代码里。

进一步扫描：这个 15GB 的 `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`，2054 个 tensor 里 **351 个 `comfy_quant` 字段，251 个损坏**，而且损坏层集中在 2~49，层 0~15 大部分完好。不是随机坏，是特定 tensor 的量化元数据被破坏。

再查另一个 20GB 主模型，**200 个 `comfy_quant` 全坏**（OK=0）。

**结论：不止一个文件，是系统性损坏**——这两个模型是从桌面端 `mv` 到共享目录的，损坏模式完全一致。

## 修复过程中踩到的三个二进制格式坑

既然只有 `comfy_quant` 元数据坏了（权重 tensor 全部完好），方案是：流式读原文件，解析 header，把损坏的 `comfy_quant` 替换成正确 JSON，重写整个文件。但 safetensors 的二进制格式有三个坑，前两个让我生成了两个打不开的"修复文件"。

### 坑 1：F8_E4M3 是 1 字节，不是默认的 4 字节

第一次重写后，`safe_open` 报 `invalid shape, data type, or offset for tensor`。我用 Python 自查 offsets 却发现全部合法——矛盾。

逐 tensor 排查后发现：脚本里 `dtype_size` 字典**缺了 `F8_E4M3`**，它默认返回 4，但 F8 实际是 1 字节。这个模型有 350 个 F8_E4M3 tensor，每个被多算 3 字节，导致我算出的总数据 20.26GB 对不上实际文件 15.69GB，offsets 全部越界。

修复：`dtype_size` 补上 `F8_E4M3: 1`。

### 坑 2：header 必须填充到 8 字节对齐

第二次重写后还是报同样的错。对比原文件和修复文件的 header 长度，差了 3 字节：原 231400，修复 231397。

safetensors 要求 **`8 + header_len` 必须是 8 的倍数**（header 后面要 padding 到 8 字节对齐）。

- 原文件：`8 + 231400 = 231408`，231408 / 8 = 28926（整除）
- 我的修复：`8 + 231397 = 231405`，231405 / 8 = 28925.625（不整除）→ safetensors 的 Rust 校验拒绝

修复：重写时把 header padding 补到 `(8 + len) % 8 == 0`。

### 坑 3：替换 JSON 必须保持原字节长度

我替换损坏字段时，把 55 字节的坏数据换成了 52 字节的 JSON，导致所有后续 tensor 的 offset 全偏了。

更隐蔽的是：**safetensors 的 `comfy_quant` 不是紧凑 JSON**。损坏数据长度 72，我试了紧凑格式的 `{"format":"int8_tensorwise","convrot":true,"convrot_groupsize":256}` 只有 67 字节，对不上。最后发现 `json.dumps` 默认带空格（`"format": "int8_tensorwise", "convrot": true, ...`）正好 72 字节——**保存时用的就是带空格的 JSON**。

修复：替换 JSON 要**保持和原损坏数据完全相同的字节长度**（JSON + 空格 padding），这样所有 tensor 的 offset 都不变，整个文件只改元数据部分。

## 结果

三个坑全部修掉后，重写 15GB 文本编码器 + 20GB 主模型：

- 文本编码器：351 个 `comfy_quant` 全部合法（OK=351 BAD=0）
- 主模型：200 个 `comfy_quant` 全部合法（OK=200 BAD=0）

重新提交工作流，GPU 吃到 100%，显存 11.5GB/12GB，跑了 10 多分钟，**成功生成视频** `Pika_H3_Flex_REF2V_00001_.mp4`（3.0M）。

## 复盘：这个案例的普适教训

1. **报错位置 ≠ 根因位置**。`UnicodeDecodeError` 看起来像"代码解码问题"，实际上是"文件里存的字节本身就是坏的"。遇到二进制文件报解码/格式错，第一件事是绕过所有库、按偏移直接读原始字节，确认坏的是文件还是读取路径。

2. **Python 自查 ≠ 库的校验**。我的 Python 检查说 offsets 全部合法，但 safetensors 的 Rust 校验还是拒绝——因为它校验的是更严格的规则（8 字节对齐）。**不要用你自己的宽松检查去推断库会接受什么**，直接对照原始文件的二进制布局。

3. **"修复"最容易错在偏移计算**。重写二进制容器时，任何一个 tensor 的长度变了（字节数、padding、字段长度），后面所有 tensor 的 offset 全崩。最稳的做法是**保持替换内容的字节长度不变**，让整个文件的布局零扰动。

4. **系统性损坏值得警惕**。一个文件坏可能是巧合，两个文件坏在同样的字段上，说明是源头问题（这里是从桌面端迁移时的损坏）。修复前先扫一遍同目录其他模型，避免修完一个又踩下一个。
