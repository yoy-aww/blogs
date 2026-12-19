---
title: "PyCharm AI 报「Try again once discovery completes」,重试一万次也没用:其实是 BYOK 供应方把模型列表筛成了空"
date: 2026-12-19 09:00:00
type: tech
permalink: /2026/12/19/junie-byok-model-discovery-empty/
tags:
  - JetBrains
  - Junie
  - ACP
  - BYOK
  - 排障
  - 模型发现
categories:
  - 技术分享
description: "PyCharm 的 AI 智能体（Junie）报 AcpExpectedError: could not restore the session model while model discovery is in progress. Try again once discovery completes. 这句「重试」是误导——模型发现早就结束了，结果是确定性的空列表。根因：自定义 OpenAI 兼容端点返回的 7 个模型 ID 全都不在 Junie 的已知模型目录里，被模型策略丢弃成 models=[]；加上会话 settings.json 钉死了一个切换供应方后已不存在的模型。记录如何从 .junie 进程日志里拿到确定性证据链，并给出官方自定义模型 profile 的修复。"
---

## 一句话结论

**「Try again once discovery completes」这句话是纯误导。** PyCharm AI 智能体（Junie）报的这个错，根因不是「发现还没完成、让你等等再试」——重试一万次也没用，因为模型发现**早就结束了，而且结果是确定性的空列表**。真正的原因是三层：

1. 你的 BYOK（自带模型）端点返回了 7 个模型 ID，但**这 7 个 ID 全都不在 Junie 的已知模型目录里**，被模型策略一个不剩地丢弃 → `models=[]`
2. 供应方整体因「没有任何可用模型」被拒，选择器里一个模型都没有（`available=` 为空）
3. 而当前会话 `settings.json` 里**钉死了一个切换供应方后已经不存在的模型**，prompt 时恢复它失败，抛出你看到的异常

修复不是等，是：用官方「自定义模型 profile」让 Junie 认识你的端点模型 + 开新会话不要复用钉死旧模型的会话。

## 起点：一句看起来像「临时故障」的报错

用户丢给我一句 PyCharm 的报错：

```
AcpExpectedError: Junie could not restore the session model while model
discovery is in progress. Try again once discovery completes.
```

「Try again once discovery completes」——像不像网络抖动、模型在下载、发现还没跑完？正常直觉是「等两分钟再试」。但这句话是**异常类 `AcpExpectedError` 直接抛出来的字面量**，而日志里 `models=` 已经是空的确定性结果。发现根本没在 progress，是**已经失败**了。

## 证据链：从进程日志挖出「发现返回 0 个模型」

Junie 不是 PyCharm 主进程，是独立拉起的 ACP 进程，日志在 `C:\Users\aww\.junie\logs\`。报错那一轮的真实进程日志（`log-2026-12-18_111340-pid-18176.log`）里，因果链是完整的：

**第 1 步：发现跑完了，但筛出 0 个模型。**

```
ModelListingClient - ids with no known model:
  [sensenova-6.8-flash-lite, kimi-k3, deepseek-flash, sensenova-6.8-flash,
   glm-5.3, sensenova-u1.6-lite, sensenova-6.9-flash]
Model discovery for the OpenAI proxy at http://127.0.0.1:2246/byok.1cc498a1...openai:
  Listed(models=[], wireNames={}, catalog=null)
```

你的端点（token.sensenova.cn）确实只返回这 7 个模型——我自己 curl `/v1/models` 验证过，返回的就这些。但**这 7 个 ID 全都不在 Junie 的已知模型目录里**，于是被模型策略逐个丢弃，`Listed(models=[])`。

**第 2 步：供应方整体被拒。**

```
ModelsState - Proxy 'openai' (kind=OpenAI): its model policy allows none of the
  models available here, so it is not offered in the picker. Configured ids: []
ACP[model-select]: ... modelInSettings=gpt-6.1-terra providerInSettings=openai
                  selected=null available=
```

`available=` 是空的 → 选择器里一个模型都列不出来。

**第 3 步：会话钉死了一个恢复不了的模型。**

`C:\Users\aww\.junie\sessions\session-261218-110822-1gdc\settings.json`：

```json
{"model":{"modelId":"gpt-6.1-terra","providerCode":"proxy:openai",
          "providerSettingId":"openai"}}
```

`gpt-6.1-terra` 是早上 11:08 你还没切供应方时缓存下来的——那轮日志（`pid-3068`）里它 `available=` 列出了 15 个 `gpt-*` 模型，一切正常。切到 sensenova 后这个 ID 已经不存在了，却还钉在会话里。

**第 4 步：prompt 时恢复失败，抛异常。**

关键佐证是时间线——**发现完成后 4.8 秒就抛错了，不是超时**：

```
11:13:51.802  ACP[model-select]: ... selected=null available=
11:13:56.898  AwaitStateFlow - Still waiting for: configured provider runtime selection
              . Current value: Success(value=null)
11:14:01.943  AcpExpectedError: Junie could not restore the session model ...
```

「restore」指的就是恢复 `settings.json` 里那个 `gpt-6.1-terra`。4.8 秒内就失败，说明它根本没在等任何「发现完成」，是直接撞上了一个确定性的死结。

## 一个容易混淆的兄弟问题：503 model_not_found

排查时还看到早上 11:09 那一轮走的是另一个 BYOK 供应方「幻城API」（`byok.337f6f7a...`），报的是：

```
503 {"error":{"code":"model_not_found",
  "message":"No available channel for model gpt-6-luna under group auto (distributor)..."}}
```

这是**通道侧没有这个模型**，跟今天的错误不是同一个——但都指向同一件事：**你现在两个 BYOK 端点都不提供 Junie 认识的 `gpt-*` 模型**。所以别把 503 当成今天这个问题的根因，它们只是「同病相怜」。

## 修复：官方自定义模型 profile

JetBrains 官方文档（junie.jetbrains.com/docs/custom-llm-models.html）明确说自定义模型 profile 就是「endpoint 列的模型 ID Junie 不认识」的解法。我写好：

**`C:\Users\aww\.junie\models\sensenova.json`**

```json
{
  "baseUrl": "https://token.sensenova.cn/v1/chat/completions",
  "id": "sensenova-6.8-flash-lite",
  "apiType": "OpenAICompletion",
  "apiKey": "<你的 key>"
}
```

key 是从 Hermes 自己的 config 里取的（这个会话就跑在它上面），并且**实测过端到端可用**：`/v1/models` 正常返回，`/v1/chat/completions` 返回了 `{"content":"OK"}`——不是「应该能用」，是真的能通。

## 你要做的两件事（缺一不可）

**1. 开新会话，不要复用现在这个。** 现有会话的 `settings.json` 钉死了 `gpt-6.1-terra`，profile 生效前它是恢复不了的——这就是那个错误的直接来源。复用旧会话 = 继续报错。

**2. 在 Air 面板把模型选成 sensenova 的模型**（profile 写好后它才会出现在列表里）。如果选择器仍空，把 provider 切到「幻城API」那个配置试试——它至少提供 `auto`、`DeepSeek-V4.1-Flash`、`glm-5.3`、`kimi-k3.1-pro` 等模型。

## 验证命令

改完后跑这条，看新日志里 `ACP[model-select]` 那行的 `selected=` 和 `available=` 是否非空：

```bash
grep -i "model-select\|ids with no known model" \
  "C:/Users/aww/.junie/logs/$(ls -t C:/Users/aww/.junie/logs/ | head -1)"
```

`selected=` 有值 + 不再出现 `Proxy 'openai'... not offered in the picker`，就是修好了。

## 一个坦白的不确定点

**profile 文件名 → 选择器里显示的标签**这个映射我没能实测：Junie 不在 PATH 上（只有 PyCharm 拉起的进程），我没法直接起 ACP 客户端验证。如果新会话里选择器仍空，把 profile 里的 `"id"` 换成 `sensenova-6.9-flash`（同端点、也是 sensenova 自家模型）再试。

## 这个坑的通用价值

「**等发现完成再试**」是这类报错里最常见也最误导的文案。判断标准其实很简单：**看日志里 `Listed(models=[...])` 的结果是不是确定性空列表，而不是看异常文案。** 如果发现返回了确定性的 0 个模型，那跟「进度」无关，是「策略层把可用模型筛没了」——要么端点 ID 不在已知目录（用自定义 profile），要么会话钉死了失效模型（开新会话）。下次看到 `could not restore the session model` 这类字眼，别再等，直接去挖「模型发现把什么筛成了空」。
