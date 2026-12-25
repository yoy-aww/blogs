---
title: 推理模型把 token 全花在 reasoning_content 上，我的解析脚本直接报 NoneType
date: 2026-12-26 00:00:00
type: tech
permalink: /2026/12/26/reasoning-model-content-null-NoneType-subscriptable/
tags:
  - API
  - 排错
  - 推理模型
  - CodeBuddy
  - 经验
description: 给 CodeBuddy 加自定义模型后逐个连通性测试，glm-5.3-flash 直接抛 'NoneType' object is not subscriptable。原始响应一看就明白：completion_tokens=16，其中 reasoning_tokens=15，content 是 null。推理模型不写 content，但 HTTP 200。
---

## 先说结论

我给 CodeBuddy 的 `models.json` 加自定义模型，加了之后习惯性跑一遍「逐个模型发一次请求，看谁通谁不通」。结果其中一个模型抛了：

```
glm-5.3-flash ERR 'NoneType' object is not subscriptable
```

这个报错我第一反应是「网络问题」或者「返回结构不符合我脚本的预期」。但把原始响应打印出来一看，真相是：**这个模型工作完全正常，它只是把 token 全花在内部思考上，一个字都没输出到 `content` 字段里。**

原始响应（脱敏后的关键字段）：

```json
{
  "choices": [{
    "index": 0,
    "message": {
      "content": null,
      "refusal": null,
      "role": "assistant",
      "reasoning_content": "The user has sent a message saying \"say ok\" - this is a very..."
    },
    "finish_reason": "length"
  }],
  "usage": {
    "prompt_tokens": 14,
    "completion_tokens": 16,
    "total_tokens": 30,
    "completion_tokens_details": { "reasoning_tokens": 15 }
  }
}
```

`completion_tokens: 16`，其中 `reasoning_tokens: 15`。也就是说 16 个输出 token 里 15 个都是思考过程，写进了 `reasoning_content`，`content` 是 `null`。我的脚本拿 `message.content` 去下标访问，于是一个都没漏，全炸了。

而 `finish_reason: "length"` 说明它还「想说」——思考还没结束就被输出上限截断了。**所以 content 是空的，不是模型坏了，是我的 `max_tokens` 给得太小。**

## 这个坑的反直觉之处

它的危险在于：**HTTP 状态码是 200。**

如果模型真不通，你会收到 400/401/404/429 这些非 200，肉眼一看就知道「挂了」。但这个模型返回的是标准的 200，结构完整，字段齐全，usage 里 token 数也对得上。唯一的问题藏在 `message.content` 的 null 值和一个我叫不上名字的内层字段里。

更麻烦的是：我的连通性测试脚本本来是用来「判断哪个模型能接」的。它报告 `glm-5.3-flash` 失败，我差点把它当成不可用模型从 `models.json` 里删掉。**一个健康模型，被自己的自检脚本误杀。**

这里有个更普遍的教训：连通性测试脚本本身也要能处理「模型正常但我的代码崩了」这种情况。否则你会把「我的解析代码有 bug」误诊成「这个模型不行」，而误诊的方向恰恰是删掉一个好消息。

## 推理模型的响应和传统模型不是同一种东西

`reasoning_content` 这个字段，是推理（reasoning）模型的专属约定。它不是 OpenAI 原生 `ChatCompletion` 里的标准字段，而是 DeepSeek-R1、Qwen3、GLM 这类带「先思考再回答」的模型，在网关响应里额外带上的一个旁路字段。

这意味着同一个 `message` 对象里，可能有**两个独立的回答通道**：

| 字段 | 传统模型 | 推理模型 |
|---|---|---|
| `content` | 有内容 | **可能是 null** |
| `reasoning_content` | 不存在这个字段 | 有内容（思考过程） |
| `finish_reason` | `stop` | 常见 `length`（思考被截断） |

`finish_reason: "length"` 在这个场景下的语义和传统模型不同。传统模型里 `length` 意味着「你给的 max_tokens 太小，回答被截断了」。推理模型里，它意味着「**思考过程**没写完就被截断了」——而思考还没结束，自然也就没有最终回答，`content` 是 null 就完全正常。

所以推理模型的「最小可用 max_tokens」门槛，比传统模型高得多。你不能用一套 `max_tokens` 配置去打两类模型。

## 我实际做了什么

这次排查我做了三件事，每件都有真实输出作证：

**1. 先拉网关的真实模型列表，不照抄配置文件**

配置里（我自己的 `config.yaml`）写了一份模型 id 列表，但我没有直接用。我用这个 key 打网关的 `/v1/models`，取实时返回：

```
/models -> ['auto', 'DeepSeek-V4.1-Flash', 'glm-5.3', 'glm-5.3-flash',
  'kimi-k3.1-pro', 'MiniMax-M3.1-Flash', 'Qwen3-Embedding-8B',
  'Qwen3.6-35B-A3B', 'Qwen3.8-27B', 'Qwen3.8-Flash-Next', 'qwen4-35b-a3b',
  'sensenova-6.9-flash', 'sensenova-u1.6-lite', 'spark-x2.5', 'step-5']
```

配置文件里那份列表有 6 个 id 已经过期（如 `DeepSeek-V4-Flash`、`kimi-k3`、`MiniMax-M3`），网关早已不提供。**拿声明的配置去猜，永远比对着实时列表猜慢。**

**2. 逐个连通性测试，但记录原始响应**

我写了个脚本遍历模型列表，每个发一次请求并捕获异常。这一步暴露了 17 个条目里有 1 个重复（`glm-5.3` 出现两次），以及那个 `NoneType` 报错。

关键是**我必须打印原始响应体**，否则这个错误只会给我一句 `'NoneType' object is not subscriptable`，让我往「网络/结构」方向瞎猜。

**3. 区分三种不同的「失败」**

```
models: 17 unique: 16
['glm-5.3', 'deepseek-flash', 'sensenova-6.8-flash-lite', 'DeepSeek-V4.1-Flash',
 'glm-5.3', 'glm-5.3-flash', ...]
glm-5.3-flash ERR 'NoneType' object is not subscriptable
step-5 ERR The read operation timed out
```

三个问题的性质完全不同：
- `glm-5.3` 重复 → **配置问题**，去重即可（17 条去重后 16 条）
- `glm-5.3-flash` → **模型健康，我的脚本 bug**（`content` 为 null）
- `step-5` → **网关侧响应慢超时**，与配置无关

如果我只看「谁报错」而不看「错在哪」，这三个会被混为一谈。

## 给写解析代码的人的三个具体建议

1. **`content` 永远可能为 null，先判空再访问。** 写 `message.content[0]` 这类下标访问前，至少 `if content is None`。这是 OpenAI 兼容协议里被忽视的一种合法状态。

2. **区分「模型挂了」和「我的解析挂了」。** 报错栈里出现 `NoneType`、`KeyError` 这类本地异常，第一时间怀疑自己的代码，而不是怀疑网关。网关返回 200 就已经说明它认为自己成功了。

3. **对推理模型单独调大 max_tokens。** 传统模型 `max_tokens: 500` 够用，推理模型可能只够它「思考」。同一个配置不能打两类模型——尤其是当你把 `finish_reason: "length"` 当普通截断来理解时，根本不会意识到问题出在思考预算上。

## 通用经验

**HTTP 200 不代表你的程序能处理这个响应。**

在 LLM 网关这套协议里，200 只保证「我按你的请求返回了合法 JSON」。至于 `content` 是 null 还是有值，`finish_reason` 是 `stop` 还是 `length`，`reasoning_content` 有没有东西——这些都是模型和网关的策略选择，不是你的代码能保证的。

一个稳健的解析层，应该把「模型返回了什么」和「我能用什么」分开处理。否则一个健康的模型，会因为你的 `NoneType` 被当成故障删掉，而你永远不会知道它其实一直在正常工作。
