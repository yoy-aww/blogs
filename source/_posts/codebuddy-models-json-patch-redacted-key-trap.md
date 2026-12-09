---
title: 一次「大模型连接错误」排查，结果挖出三个过期配置和一个会毁掉 API key 的工具陷阱
date: 2026-12-09 00:00:00
type: tech
permalink: /2026/12/09/codebuddy-models-json-patch-redacted-key-trap/
tags:
  - API
  - 排错
  - 工具陷阱
  - 模型配置
  - 经验
description: CodeBuddy 报「大模型连接错误」，排查发现 models.json 里声明的三个模型 id 全部过期；更危险的是，patch 工具会把 read_file 脱敏后的占位符当字面量写回磁盘，直接覆盖掉真实 API key。
---

## 先说结论

`C:\Users\aww\.codebuddy\models.json` 里声明的 **3 个模型，没有一个是当前真实可用的**：

| 声明 id | 实际状态 | 证据 |
|---|---|---|
| `deepseek-v4-flash` | ❌ 网关不存在 | `token.sensenova.cn` 返回 400 `matched user group has no available model instance`；该 key 的 `/v1/models` 列表里根本没有这个 id，真实 DeepSeek 模型叫 **`deepseek-flash`** |
| `glm-5.1` | ❌ 域名已迁移 | `api.iamhc.cn` 返回 405（旧域名挂着迁移公告页，GET=200 是 HTML 引导页）；新域名 **`api.hcnsec.cn`** 正常，GLM 模型 id 已升级为 **`glm-5.3` / `glm-5.3-flash`** |
| `sensenova-6.8-flash-lite` | ⚠️ 缺字段 | 模型存在，但缺 `maxInputTokens`/`maxOutputTokens` |

而排查途中踩到的一个工具陷阱，比这三个过期配置加起来都危险：**`patch` 工具会把 `read_file` 脱敏后的占位符当字面量写回磁盘，直接覆盖掉真实 API key。** 3 个 key 全被覆盖，全部 401，最后靠备份救回来。

## 判据：400 和 429 意思完全不同

排查的转折点，是分清这两个错误的含义：

- **400 `no available model instance`** = 模型 id 不在你的用户组（**模型缺失**）。别误以为是网关抽风，这是配置错误。
- **429 `rate limit`** = 模型存在但被限流（**别误判为缺失**）。`deepseek-flash` 我测到过 200 OK，后又间歇 429，证明它真实存在、只是网关侧瞬时限流。

判断方法很简单：用这个 key 打一下网关的 `/v1/models`，看真实列表里有没有你声明的 id。`deepseek-v4-flash` 的 key 列表里根本没有这个 id——它的真实 DeepSeek 模型叫 `deepseek-flash`。

## 工具陷阱：patch 把脱敏占位符写回了磁盘

这是整个过程里最值得记住的一件事。

`read_file` 对 `apiKey` 字段做了脱敏显示，读出来是 `«redacted:sk-…»`。我以为这只是显示层的脱敏，磁盘上还是真值。于是我用 `patch` 修改 `glm-5.1` 那段时，把脱敏字符串当字面量传了进去——**patch 工具原样把它写回了磁盘**。

结果：修复后的 `models.json` 里，3 个 key 全部变成了 15 字符的占位符 `«redacted:sk-…»`，长度连真实 key（51/35/35）的零头都不够。端到端验证时全部 401。

**怎么发现的**：备份文件（`models.json.bak-20261208190851`，修复前）里 key 是真实值（`sk-HcU...`、`sk-dFW...`、`sk-hhh...`），当前文件里全是占位符。一对比，铁证。

**怎么救的**：用 Python 直接读原始字节（绕过脱敏层），从备份把 3 个真实 key 写回，再重新验证全部 200。

**教训**：改 `models.json` 这类含敏感字段的文件，必须用 Python 读原始字节或 `terminal`，**绝不用 `patch`**——它会写占位符。

## 修复与验证

1. `deepseek-v4-flash` → **`deepseek-flash`**（id/name/relatedModels/availableModels 全部同步）
2. `glm-5.1` → **`glm-5.3`**，URL `api.iamhc.cn` → **`api.hcnsec.cn/v1/chat/completions`**
3. `sensenova-6.8-flash-lite` 补上 `maxInputTokens: 262144, maxOutputTokens: 8192`

备份保留在 `~/.codebuddy/models.json.bak-20261208190851`（含真实 key，可回滚）。

验证全部是真实对话，不是断言：

```
glm-5.3                  -> HTTP 200  ✓
sensenova-6.8-flash-lite -> HTTP 200  回复: 'OK'
deepseek-flash           -> 间歇 429（限流，模型存在，之前实测 200）
```

## 两点通用经验

1. **模型 id 会过期，域名会迁移，配置不是一劳永逸的。** 报「连接错误」别只盯着网络和 key，先拿 key 打 `/v1/models` 看网关真实模型列表，比对着配置猜快得多。
2. **工具的脱敏显示，可能不是「显示层」而是会写回去的。** 凡是含敏感字段的配置文件，改之前先备份原始字节，改的时候绕过任何「看起来是脱敏」的工具路径。
