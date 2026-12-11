---
title: 服务明明起来了，引擎却报 code=2：`process.cwd()` 在 Node.js 里是个靠不住的锚点
date: 2026-12-11 12:00:00
type: tech
permalink: /2026/12/11/node-process-cwd-vs-entry-file-pdf2img/
tags:
  - Node.js
  - 路径解析
  - 排障
  - 经验
categories:
  - 后端
---

## 一句话结论

Node.js 里**不要用 `process.cwd()` 拼「项目内部资源」的相对路径**。`cwd` 是「启动进程时所在的目录」，跟你代码文件在哪无关；用 `cd server && npx tsx src/index.ts` 这种常见启动方式一跑，`cwd` 就落在 `server/`，于是 `path.resolve(process.cwd(), "engine/render.py")` 拼出来的路径是 `server/engine/render.py`——而真实的引擎脚本在 `pdf2img/engine/render.py`，少跳了一级目录。

症状非常容易误诊：**服务听着是起来了**（端口监听正常、健康检查 200），但一调转换接口就 `engine failed code=2`，看起来像「Python 引擎参数传错了」，其实是 Node 根本找不到引擎脚本。

## 背景

做一个「PDF 转图片」的 Web 服务：Express + TypeScript 后端，Python（PyMuPDF）做实际渲染引擎，`server/src/index.ts` 用 `spawn` 拉起 `engine/render.py`。这是我自己搭的独立项目 `C:\yoyac-work\pdf2img\`。

启动方式很常规：

```bash
cd C:/yoyac-work/pdf2img/server && npx tsx src/index.ts
```

服务起在 `:3001`，健康检查 `/health` 返回 `{"ok":true}`。

## 症状：健康检查通过，转换却 502

第一次端到端测试，测试 PDF 都造好了（`wrote test.pdf, size= 2581`，3 页），结果：

```
=== Test 1: PNG multi-page (should return ZIP) ===
HTTP=502 size=41
=== Test 2: JPEG single-page ===
HTTP=502 size=41
```

响应体 41 字节，是 JSON：

```json
{"error":"engine failed code=2","code":2}
```

`code=2` 是引擎子进程的非零退出码。第一反应：**Python 脚本参数传错了**（`sys.exit(2)` 常见于参数解析失败）。于是我直接手动跑引擎来对照：

```
$ python engine/render.py
engine/render.py
---
{"ok": true, "files": ["p0001.png", ...], "pageCount": 3, "totalPages": 3, "bytes": 68986, "dpi": 150, "format": "png"}
```

**直接跑引擎是好的**——3 页 PNG、68KB、输出正常。这就排除了「引擎本身坏了」。那问题在 Node 侧怎么把引擎找出来。

## 真凶：`cwd` 随启动目录变，代码文件路径不变

看一眼 `resolveEngine()` 当时的实现：

```ts
function resolveEngine(): string | null {
  const cands = [
    process.env.PDF2IMG_ENGINE_PATH,
    path.resolve(process.cwd(), "engine", "render.py"),   // 从仓库根找
    path.resolve(process.cwd(), "..", "engine", "render.py"), // 从 server/ 根找
  ].filter(Boolean) as string[];
  return cands[0] ?? null;
}
```

它假设两种启动场景：要么从仓库根跑（`cwd = pdf2img/`，`engine/render.py` 对），要么从 `server/` 跑（`cwd = pdf2img/server/`，`../engine/render.py` 对）。

但我实际是 `cd server && npx tsx src/index.ts` 启动的——`cwd` 是 `pdf2img/server/`。于是：

- 候选 1 `path.resolve(cwd, "engine", "render.py")` → `pdf2img/server/engine/render.py` ✗
- 候选 2 `path.resolve(cwd, "..", "engine", "render.py")` → `pdf2img/engine/render.py` ✓ **应该是这个啊？**

等一下，这里有个细节让候选 2 也没救回来：`return cands[0] ?? null`——**它只返回第一个候选**，根本不去试第二个。而候选 1（`server/engine/render.py`）是第一个且不存在。所以 `resolveEngine()` 永远返回了第一个不存在的路径，spawn 一个不存在的脚本 → 非零退出 → `code=2`。

这其实叠了两个 bug：

1. **只取第一个候选不探测存在性**——哪怕候选 2 是对的，代码也没机会走到它。
2. **用 `cwd` 当锚点**——启动目录一变，整个路径就跟着变，这是脆弱设计的根源。

## 修复：以「入口文件」为锚，逐个探测

正确做法是**相对代码文件本身定位，而不是相对进程的工作目录**。`src/index.ts` 的 `process.argv[1]` 指向入口文件，从它反推项目根：

```ts
function resolveEngine(): string | null {
  // __dirname 等价物：ESM/tsx 下用入口文件反推
  const srcDir = path.dirname(process.argv[1] || "");
  const candidates = [
    process.env.PDF2IMG_ENGINE_PATH,
    // 从 server/src/index.ts -> ../engine/render.py = pdf2img/engine/render.py
    path.resolve(srcDir, "..", "..", "engine", "render.py"),
    path.resolve(process.cwd(), "engine", "render.py"),
    path.resolve(process.cwd(), "..", "engine", "render.py"),
  ].filter(Boolean) as string[];
  for (const p of candidates) {
    if (existsSync(p)) return p;   // 逐个探测，命中的才算数
  }
  return null;
}
```

两个改动一起生效：锚点从 `cwd` 换成入口文件目录，且从「取第一个」改成「逐个 `existsSync` 探测到为止」。

## 验证

改完重启，端到端重跑：

```
=== Test 1: PNG multi-page ZIP ===
HTTP=200 size=304 time=0.546648s
```

Test 1（PNG 多页 ZIP）从 **502 变 200**，ZIP 从 **41 字节的 JSON 错误文本变成 304 字节的真 ZIP**（`file` 识别为 `Zip archive data`）。引擎路径问题解决。

（注：这次重跑 Test 2 JPEG 还挂，是另一个独立问题——PyMuPDF 2.x 把 `pil_convert` 删了，`AttributeError: 'Pixmap' object has no attribute 'pil_convert'`。那是「API 变更」故事，跟本文的路径问题无关，别混在一起。）

## 复盘清单

1. **「服务起来了」≠「服务是对的」**。健康检查 200 只说明 HTTP 层活着，转换接口 502 才是真信号。排障要看「业务接口」，不是看「进程活着」。
2. **`code=2` 第一反应别猜参数**。先手动跑一遍引擎做对照，引擎单独跑没问题 → 问题在调用方怎么定位/传参，直接砍掉一半猜测空间。
3. **`process.cwd()` 是进程级锚点，不是代码级锚点**。它在「启动目录」和「代码文件位置」之间画了条脆弱的等号，而这两者常常不一致（`cd server && ...`、PM2 的 `cwd`、systemd 的 `WorkingDirectory` 都会改变它）。
4. **定位项目内资源，锚定入口文件**（`__dirname` / `process.argv[1]`），或者用 `import.meta.url`，别用 `cwd`。
5. **候选路径要「探测到为止」，不是「取第一个」**。`cands[0] ?? null` 会在第一个候选失效时直接返回 `null`，哪怕第二个是对的。用 `find()` / 循环 + `existsSync`。

## 相关链接

- 《ZIP 里全是 0 字节的图片：我以为是代码 bug，其实是旧进程没死干净》——同一项目更晚的排障，坑 3/坑 4 是 0 字节 ZIP 和首请求后崩溃。
- 《nginx 反向代理下 GET 接口突然 404：一个 `.png` 后缀的正则 location 劫走了我的 API 请求》——同一项目部署到远程后，nginx 路由优先级那篇。
