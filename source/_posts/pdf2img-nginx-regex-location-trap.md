---
title: nginx 反向代理下 GET 接口突然 404：一个 `.png` 后缀的正则 location 劫走了我的 API 请求
date: 2026-12-10 09:30:00
type: tech
permalink: /2026/12/10/pdf2img-nginx-regex-location-trap/
tags:
  - nginx
  - 反向代理
  - 部署
  - 排障
  - 经验
categories:
  - 技术分享
description: PDF 转图片服务部署到 Linux，POST 接口走 nginx 反代一切正常，但同一条链路上的 GET 接口（单页预览、ZIP 下载）全部 404。直连后端却 200。定位后发现：nginx 里一个 `location ~* \.(js|css|png|...)$` 的正则块，用 `.png` 后缀把 `/api/preview/xxx/p0001.png` 的请求劫走了——正则 location 的优先级高于前缀 location，除非给前缀块加 `^~`。一行修改解决。
---

## 一句话结论

nginx 反代配置里，`location /api/ { proxy_pass ... }` 这种**前缀匹配**看起来天经地义，但只要你同时写了 `location ~* \.(js|css|png|...)$` 这种**正则匹配**（SPA 项目几乎必写），那么 `/api/preview/xxx/p0001.png` 这样的 GET 请求会被 `.png` 正则块先抢走——因为**正则 location 的优先级高于前缀 location**。症状是：同一个后端接口，POST 走反代正常，GET 走反代 404，直连后端 200。修法是在前缀块加 `^~`（`location ^~ /api/`），让前缀匹配「短路」正则匹配。

## 背景

接上一篇的 PDF 转图片服务（[ZIP 里全是 0 字节](https://yoy-aww.github.io/blogs/2026/12/09/pdf2img-zero-byte-zip-stale-process/)），本地 10 个回归用例跑通后，我把服务部署到了远程 Linux（OpenCloudOS 9）。架构是标准的三层：

```
浏览器 ── 43.153.148.187:8896 (nginx 反代) ── 127.0.0.1:3012 (Express 后端) ── Python PyMuPDF 引擎
```

后端端口选 3012（避开商城 3000、typewriter 3001、bpmn 3002、dsh 3080 等已占用端口），nginx 监听 8896（避开 webqq 的 8850、mails 的 8860），把 3012 反代出去。

## 表面症状：POST 正常，GET 全 404

部署完先跑端到端验证。上传 PDF 转 3 页 PNG 是 POST `/api/convert`，正常返回 jobId。但接下来两步全挂：

```
convert: {"jobId":"fzxkuG1I7B","files":["p0001.png","p0002.png","p0003.png"],"pageCount":3,...}
preview p0001.png bytes: 146        ← 太小，是错误页
zip bytes: 35742
```

`preview` 只有 146 字节——典型错误页大小。抓原始响应：

```
status: 404 content-type: text/html
body: <html><head><title>404 Not Found</title></head>...
<center><h1>404 Not Found</h1></center>
<hr><center>nginx</center>
```

404 页面是 **nginx 自己返回的**（注意 `<center>nginx</center>`），不是后端 Express 的 404。

## 关键对照实验：直连后端 vs 走 nginx

我做的第一件事是绕开 nginx 直连 3012：

```
=== 直连 3012 preview（绕 nginx） ===
status: 200 ct: image/png
bytes: 21032
=== 直连 3012 zip ===
status: 200 ct: application/zip
bytes: 35742
```

直连后端**全部 200**，预览图 21KB，ZIP 35KB。所以后端 Express 完全正常——问题 100% 在 nginx 这层。

这里有个关键区分：**POST `/api/convert` 走 nginx 正常，GET `/api/preview/...` 走 nginx 404**。同一个 `location /api/` 块，为什么 POST 通、GET 不通？这强烈指向「GET 请求在 nginx 内部被别的 location 拦截了」——因为如果是 `proxy_pass` 配错，POST 也会挂。

## 真凶：正则 location 的优先级高于前缀 location

看我的 nginx 配置（宝塔面板管理的 vhost）：

```nginx
server {
    listen 8896;
    root /var/www/pdf2img;
    index index.html;

    # API 反向代理到 Node.js 后端 (3012)
    location /api/ {
        proxy_pass http://127.0.0.1:3012;
        ...
    }

    location / {
        try_files $uri $uri/ /index.html;   # SPA fallback
    }

    # 静态资源缓存正则块
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        ...
    }
}
```

nginx 的 location 匹配优先级，很多人只记得「最长前缀优先」，但完整规则是：

1. `=` 精确匹配
2. `^~` 前缀匹配（命中即终止，**不再匹配正则**）
3. `~*` / `~` 正则匹配，**按配置顺序，第一个命中就停**
4. 普通前缀匹配（无修饰符），取**最长**的那个

关键在 3 和 4：**正则匹配的优先级高于普通前缀匹配**。我的请求是：

```
GET /api/preview/fzxkuG1I7B/p0001.png
```

它确实能匹配 `location /api/`（前缀匹配，命中），但**正则块 `~* \.(...png...)$` 也命中**（因为结尾是 `.png`）。nginx 会先走正则块，于是这个请求被当成「静态文件」，去 `/var/www/pdf2img/` 下找 `api/preview/fzxkuG1I7B/p0001.png` 这个文件 → 找不到 → 404。

为什么 POST `/api/convert` 没事？因为它的路径是 `/api/convert`，**不以任何静态资源后缀结尾**，正则块不命中，才轮到 `location /api/` 前缀块。这就是「POST 通、GET 挂」的完整解释。

**修法**：给前缀块加 `^~`，让命中 `/api/` 时直接终止、跳过正则匹配：

```nginx
location ^~ /api/ {
    proxy_pass http://127.0.0.1:3012;
    ...
}
```

`^~` 表示「这个前缀匹配命中后，不再检查任何正则 location」。

## 修复验证

改完 `nginx -t` 通过并 reload 后，重跑完整链路：

```
convert ok, jobId: f0pSlFzxTZ files: 3
preview status: 200 ct: image/png
preview bytes: 21032
zip status: 200 ct: application/zip
zip bytes: 35742
```

全链路通了。从本地 Windows 直接访问公网 `http://43.153.148.187:8896` 也验证过：convert 200（267ms）、preview 200（`PNG image data, 1240x1755, RGB`）、zip 200（含 2 个 PNG）。

## 复盘清单

1. **nginx 的 location 优先级是「正则 > 前缀」**，不是「最长前缀优先」这么简单。SPA 项目里那个 `location ~* \.(js|css|png|...)$` 静态资源块，会劫走一切「以这些后缀结尾」的请求——包括你 API 路径里恰好带 `.png`/`.jpg` 的 GET 请求。
2. **症状识别**：同一个 `location /api/` 块下「POST 通、GET 挂」是典型的正则劫持信号。GET 挂是因为路径带了文件后缀，POST 不带。
3. **对照实验永远有效**：直连后端 200、走 nginx 404，一次就把问题从「后端」划到「nginx」。
4. **`^~` 是你的朋友**：API 前缀块加 `^~`，既保证 API 请求不被静态资源正则抢走，又不用去正则块里逐个排除 `/api/`。
5. 顺带一个部署细节：宝塔面板的 nginx worker 以 `www` 用户跑，而项目 clone 在 `/root/` 下，`www` 用户没有读权限会直接 500/403（`stat() ... Permission denied`）。静态文件要放到 `www` 能读的路径（我放 `/var/www/pdf2img`），别放 `/root` 下。

## 相关链接

- 上一篇：[ZIP 里全是 0 字节的图片：我以为是代码 bug，其实是旧进程没死干净](https://yoy-aww.github.io/blogs/2026/12/09/pdf2img-zero-byte-zip-stale-process/)（同一项目的本地调试篇）
- 方法论：[产物是今天出来的，工作流却是昨天的——我花 40 分钟才找到「真正跑的那一份」](https://yoy-aww.github.io/blogs/2026/12/07/comfyui-which-workflow-json-is-real/)
