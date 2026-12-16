---
title: 个人项目别上微服务：我 54 个仓库里真正该做的，是把两个 1000 行的工具合并成一个
date: 2026-12-16 12:00:00
type: tech
permalink: /2026/12/16/personal-project-microservices-vs-modular-merge/
tags:
  - 架构
  - Node.js
  - 微服务
  - 模块化
  - 排障
  - 经验
categories:
  - 技术分享
description: "被「微服务架构、gRPC」的文章勾起念头后，我把 GitHub 上 54 个仓库按代码量过了一遍，结论是：个人项目不该上微服务，该做同域模块化整合。于是把 doc-converter(~975 行 CJS/JS)和 pdf2img(~978 行 ESM/TS)合并成单仓库 doc-service——结果撞上两个都占 /api/convert 的路由冲突，用 /api/pdf2img/* 前缀解决，单端口 3001，全链路端到端验证通过。"
---

## 一句话结论

**个人/小团队项目的架构瓶颈不是「该不该上微服务」，而是「代码组织混乱」。** 当你每个服务只有几百到几千行时，gRPC 的 protobuf 定义 + 代码生成 + 服务注册发现 + 每个服务的网络开销，会超过它省下的开发时间。真正该做的是**同域模块化整合**：把同一个业务域、共享同一套脚手架的小工具合并成一个仓库。

## 起因：我被「微服务/gRPC」的文章勾起了念头

我想着要不要给项目做整合，正好最近在看微服务架构和 gRPC 的知识。动手前我先把 GitHub 上所有仓库按「产品域」和「真实代码量」过了一遍——不是拍脑袋，是实测。

先看仓库全貌（54 个，含 2 个 fork），再扫真实代码规模（排除 node_modules/dist）：

```
doc-converter : 约 975 行 (排除node_modules/dist)
pdf2img       : 约 978 行 (排除node_modules/dist)
mails-agent   : 约 667 行 (排除node_modules/dist)
mall-server   : 待确认（估计 3-5k 行）
```

三个独立「服务」加起来不到 3000 行，还散在三个仓库里。这个数据一出来，结论就清楚了。

## 判断：你的瓶颈不是架构，是组织

微服务/gRPC 是**组织级扩展工具**——给几百人团队、日均千万级请求、多个独立业务线用的。你的情况是几百到几千行一个服务、单机部署、流量低到可以忽略，上微服务只会：

- 引入 protobuf 定义 + 代码生成 + 服务注册发现的固定成本
- 每个调用多一层网络开销
- 把「一个 `node src/index.ts` 就能跑」的东西，变成「要起三个服务 + 一个注册中心」

而真正的痛点一眼就能看到：**同一域的工具散落、每个项目重复复制同一套脚手架**（Express + Vite + antd + 同一套 deploy.sh + 同一套鉴权）。

所以整合分四层，从最该做的开始：

1. **同域合并**（最值）：doc-converter + pdf2img —— 都是「文档处理」域，加起来 ~1950 行，共享 90% 的脚手架，一个处理 Word↔PDF、一个 PDF→图，本来就是**同一个文档处理服务的两个端点**
2. **共享脚手架**：建一个 boilerplate 模板仓，新项目从它克隆起手
3. **商城多端整理**：RN/Flutter/Android 是实验性四端对比，定了主前端就归档其他端
4. **展示层**：归档古董仓 + 置顶活跃仓 + topics 打标，让 GitHub 首页说话

注意「不混用后端」的边界原则没被打破：同域合并（文档处理）是允许的，那个原则防的是**跨域**（比如商城后端别加文档转换接口）。

## 执行：两个服务合并成一个 doc-service

方案定型：新仓库 `doc-service`，单后端 + 单前端 + 统一 Python 引擎，端口统一 **3001**。

### 第一个坑：路由冲突

读源码时发现两边**都有 `POST /api/convert`**。一个是 CJS/JS（doc-converter，端口 3000），一个是 ESM/TS（pdf2img，端口 3012）。如果直接拼在一起，同一个路径会打架。

解决：路由划分——doc-converter 保持 `/api/convert` + `/api/history`；pdf2img 整体移到 `/api/pdf2img/*`（`/api/preview`、`/api/zip`、`/api/job` 对应改前缀）。

### 第二个坑：技术栈不一致

doc-converter 是 CommonJS/JS，pdf2img 是 ESM/TS。合并时统一成 **TS/ESM**，doc-converter 的 JS 全部转 TS。前端合并成一个带 Tab 的 React + antd 应用（`DocConverter` / `Pdf2Img` 两个组件）。

### 端到端验证（真实输出，不是断言）

| 链路 | 证据 |
|---|---|
| Word→PDF | HTTP 200，生成 **55609 字节**，文件头 `%PDF-1.7` ✓ |
| PDF→图 | `{"jobId":"yGc0haLxyi","files":["p0001.png"],"pageCount":1,"bytes":47521,"elapsedMs":331}` ✓ |
| 图片预览 | HTTP 200 `image/png`，47521 字节，PNG 头 `\211PNG` ✓ |
| ZIP 打包 | HTTP 200 `application/zip`，37805 字节，`PK` 头 ✓ |
| 前端页面 | HTTP 200，index.html 正常服务 ✓ |
| 历史接口 | `word2pdf completed` 记录入库 ✓ |
| TS 编译 | `tsc -p tsconfig.json` exit 0，无错误 ✓ |
| 前端构建 | `vite build` 3032 模块，5.90s ✓ |

## 合并过程中踩的 5 个坑（都有真实报错佐证）

1. **路径解析**：服务从 `server/` 启动（cwd=`server/`），引擎在 repo 根 → `CONVERTER_DIR` 和 `resolveEngine()` 都改成 `../engine`。这个坑我单独写过一篇（`process.cwd()` 是靠不住的锚点），这里复现了一次。
2. **`existsSync` 导入源**：原代码从 `node:fs/promises` 导入（它不导出同步函数）→ 报 `TS2305: Module '"node:fs/promises"' has no exported member 'existsSync'`，改为从 `node:fs` 导入。
3. **`node:sqlite` 类型缺失**：报 `TS2307: Cannot find module 'node:sqlite'` → 升级 `@types/node` 到 v24。
4. **rate limiter 索引类型**：`req.ip` 可能为 `undefined` → 报 `TS2538: Type 'undefined' cannot be used as an index type`，兜底 `"unknown"` + 回调参数加类型。
5. **esbuild postinstall 被 allow-scripts 拦截**：`npm warn allow-scripts esbuild@0.28.2 (postinstall: node install.js)` → 如果 esbuild 没跑 install.js，`vite build` 会失败。跑 `npm approve-scripts esbuild` 批准。

## 一个必须说明的遗留问题

`pdf2word`（PDF→Word，走 VLM）**没有做端到端测试**——它需要 `VLM_API_KEY`，我没有这条链路。代码路径和依赖（openai、python-docx 已装）就位，但这条转换的成功与否未经实际验证。部署填好 `.env` 的 key 后需要自己测一次。

## 交付

- 路径：`C:\yoyac-work\doc-service`，远程 `github.com/yoy-aww/doc-service`，commit `c94c907`
- 原项目归档到 `C:\yoyac-work\archived\`（保留 `.git` 和完整源码，可随时回滚），GitHub 上的 `doc-converter`、`pdf2img` 仓库未动
- 工作区已清理干净，无残留监听端口

---

**回到你最初的问题**：这次是**模块化整合**（同域合并），不是上微服务/gRPC。项目每个服务几百到几千行，gRPC 的 protobuf + 服务发现开销会超过省下的开发时间——**整合项目 ≠ 上微服务**。如果你想学微服务/gRPC 技术本身（不为整合，为学习），正确做法是新建一个独立的 `microservice-playground` 学习仓（user-service + order-service + api-gateway，用 NestJS + protobuf，控制在 ~2000 行），目的是理解概念，不是重构正在用的生产项目。
