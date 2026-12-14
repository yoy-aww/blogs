---
title: SSH 里 `node` command not found，可服务器明明装了 v25——非交互 shell 不加载 nvm.sh 的坑
date: 2026-12-14 18:30:00
type: tech
permalink: /2026/12/14/ssh-nonlogin-shell-node-command-not-found-nvm/
tags:
  - ssh
  - nvm
  - node
  - 部署
  - 排障
  - 经验
categories:
  - 技术分享
description: "给一台 OpenCloudOS 9.4 服务器部署 Node 服务，`node -v` 返回 (none)、`node: command not found`，可 `nvm ls` 明明显示 v25.2.0 已装好。根因是 nvm 不是系统级二进制，它只是一个 shell 函数——只有 source 了 nvm.sh 才把 ~/.nvm/versions/node/.../bin 加进 PATH。而 `ssh host \"cmd\"` 启动的是非交互非登录 shell，不加载 .bashrc/.profile，于是这台\"装了 Node\"的机器在所有一次性 SSH 命令里都\"没有 Node\"。"
---

## 一句话结论

`ssh host "node -v"` 这种一次性命令，跑在**非交互、非登录**的 shell 里，它**不会加载 `~/.bashrc`、`~/.profile`**。而 nvm 装出来的 Node 根本不是系统级二进制——它靠 `nvm.sh` 里的一个 shell 函数，在每次被 source 时才把 `~/.nvm/versions/node/<ver>/bin` 拼进 PATH。所以会出现一个特别迷惑人的组合：**服务器上 Node 明明装好了（`nvm ls` 有 v25.2.0），但每个 `ssh host "node ..."` 都报 `command not found`**。修法不是重装 Node，而是让每个远程命令先 `source nvm.sh`，或者直接用绝对路径调 node 二进制。

## 背景

给 `43.153.148.187` 部署 PDF 转图片服务（Node 24 + Express + PyMuPDF，独立项目）。代码在本地测通了，推到 GitHub，SSH 上去跑部署脚本。第一步是摸服务器环境。

## 症状：这台机器"看起来"没有 Node

第一条探测命令（`ssh root@host "node -v || echo (none)"`）的输出：

```
=== OS ===
PRETTY_NAME="OpenCloudOS 9.4"
=== Node ===
(none)
=== npm ===
(none)
=== pm2 ===
(none)
=== nvm ===
nvm present
=== Python ===
Python 3.11.6
=== git ===
git version 2.43.7
=== nginx ===
nginx version: nginx/1.30.3
```

`node`、`npm`、`pm2` 全是 `(none)`，可 `nvm present`。第一反应是"Node 没装"。

但下一条命令里，我显式 source 了 nvm.sh 再看：

```
=== nvm 版本 ===
->      v25.2.0 *
default -> node (-> v25.2.0 *)
=== node 二进制 ===
v25.2.0
```

**Node 25.2.0 就在 `~/.nvm/versions/node/` 里躺着。** 同一个账号、同一台机器，一个 shell 说没有，一个 shell 说有。区别只在于：第二条命令开头我加了 `export NVM_DIR=$HOME/.nvm; [ -s $NVM_DIR/nvm.sh ] && . $NVM_DIR/nvm.sh`。

## 关键 A/B：同一台机器，只有 source 的差别

这是最干净的一组对照实验。部署完、PM2 已经拉起后端（监听 `:3012`）之后，我跑了两次健康检查：

**A. 不 source nvm.sh（`node` 不在 PATH）：**

```
=== 用 node 验证健康 ===
bash: line 3: node: command not found
```

**B. source 了 nvm.sh（同上，但开头先 `. $NVM_DIR/nvm.sh`）：**

```
health: {"ok":true,"ts":1796816435382,"active":0,"maxConcurrent":2,"jobs":0}
```

两条命令几乎一样，唯一差别是 B 先加载了 nvm.sh。结果一个 `command not found`，一个正常返回 JSON。

## 真凶：nvm 是 shell 函数，不是系统二进制

`nvm install 25` 干的事，是把 Node 解压到 `~/.nvm/versions/node/v25.2.0/`，**仅此而已**。它没有往 `/usr/local/bin` 或 `/usr/bin` 里放任何东西，也没改系统级 PATH。

真正让 `node` 命令可用的，是 `nvm.sh` 这个脚本里的函数：它每次被 source 时，才把 `~/.nvm/versions/node/v25.2.0/bin` **前插**到当前 shell 的 PATH 前面。也就是说：

- **交互登录 shell**（你开终端）→ 加载 `.bashrc`/`.profile` → 里面通常有一行 `[ -s $NVM_DIR/nvm.sh ] && . $NVM_DIR/nvm.sh` → `node` 可用；
- **`ssh host "cmd"`** → 这是**非交互、非登录** shell，OpenSSH 对这类命令**不读** `.bashrc`、`.profile`、`.bash_profile` → `nvm.sh` 从没被 source → `~/.nvm/.../bin` 不在 PATH → `node` `command not found`。

所以 "`ssh` 上去 node 不可用" 不代表"服务器没装 Node"，只代表"**这个 shell 的 PATH 里没有它**"。

## 部署脚本里也踩了一次

部署脚本的第一版里有一段"用 nvm 装 Node 20"的逻辑。跑到那一步时输出是：

```
==> [4/6] Node 20 (via nvm)...
nvm needs curl or wget to proceed.
N/A: version "v20" is not yet installed.
You need to run `nvm install 20` to install and use it.
```

两个问题叠着：这台机器只有 v25.2.0，脚本却硬要 `nvm install 20`；而且 nvm 下载需要 `curl`/`wget`，服务器上又没有。最后我把这段强制安装整个去掉（commit `f47d960` "fix: 部署脚本移除 nvm 强制安装，用已有 Node 即可"），改成"有 nvm 就 source，然后用系统已有的 Node；没有再报错退出"——**用已有版本，而不是强行装一个指定版本**。

## 修法（三选一，按场景）

1. **每个远程命令先 source**：`ssh host 'export NVM_DIR=$HOME/.nvm; [ -s $NVM_DIR/nvm.sh ] && . $NVM_DIR/nvm.sh; node -v'`。适合一次性验证、健康检查。
2. **绝对路径直接调二进制**：`ssh host '$HOME/.nvm/versions/node/v25.2.0/bin/node -v'`。绕开 PATH，不依赖任何 shell 初始化。
3. **部署脚本自己初始化**：脚本开头（`set -euo pipefail` 之后）就 source nvm.sh，并 `command -v node` 兜底。这才是长期可维护的做法——别指望 `ssh host "bash deploy.sh"` 的环境里 node 在 PATH 上。

## 复盘清单

1. `ssh host "cmd"` 是一次性的**非交互非登录** shell：不读 `.bashrc`/`.profile`。凡是用 dotfile 初始化的工具（nvm、pyenv、asdf、mise……），在 `ssh host "xxx"` 里都可能"消失"。
2. 看到 `node: command not found`，先别下"没装"的结论——`nvm ls` 看一眼，再 source 一下，做一次 A/B。
3. 版本管理器（nvm/pyenv）装的东西默认不进系统 PATH；"机器上有" 和 "这个 shell 能用" 是两码事。
4. 部署脚本不要把环境初始化寄望于调用方的 shell；自己在脚本里 `source` 好，并留一个 `command -v` 的明确报错。
5. 不要为了"装一个指定版本"在远程脚本里硬编码 `nvm install <ver>`——先看机器上有什么，用已有的。

## 相关链接

- 项目仓库：[yoy-aww/pdf2img](https://github.com/yoy-aww/pdf2img)
- 部署脚本：`deploy/setup-remote.sh`（commit `f47d960`）
- 服务器：`43.153.148.187`，OpenCloudOS 9.4
