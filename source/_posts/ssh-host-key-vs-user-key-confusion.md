---
title: 我把「服务器的 Host Key」当成「自己的公钥」发了三遍：SSH 授权失败的根因是 known_hosts
date: 2026-12-15 12:00:00
type: tech
permalink: /2026/12/15/ssh-host-key-vs-user-key-confusion/
tags:
  - SSH
  - 排障
  - 网络安全
  - 经验
categories:
  - 技术分享
description: 给远程服务器配 SSH 授权，我连续三遍给用户发「要贴进 authorized_keys 的公钥」都失败。用 ssh-keygen 一对照才发现：我发的那串 `AAAAC3NzaC1lZDI1NTE5AAAAIAOiG0UvufWc...` 根本不是本机 `id_ed25519.pub` 里的用户公钥，而是 `~/.ssh/known_hosts` 里**目标服务器的主机密钥（Host Key）**——两者都是 `ssh-ed25519` 开头、长度几乎一样、肉眼无法区分，只有 `ssh-keygen -lf` 算指纹才能分开。authorized_keys 只认用户公钥，塞主机密钥进去，服务器永远不认。教训：给 authorized_keys 的公钥绝不能从 known_hosts 里抄；长字符串走机器通道或先算指纹再传。
---

## 一句话结论

SSH 授权失败排查到最后一层，我发现我一直在给用户发一串**错误的东西**：

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAOiG0UvufWc+YUTSyDGmtMZ+nphEyr/8yH6ocK4414l
```

这串不是我自己机器的**用户公钥**（`~/.ssh/id_ed25519.pub` 里真实的是 `AAAAC3NzaC1lZDI1NTE5AAAAINIuG/Pv043QvdgnM/NSopD/rNAu5pqs75BWPd9+Er4V`），而是 `~/.ssh/known_hosts` 里记录的**目标服务器的主机密钥（Host Key）**。

两者都是 `ssh-ed25519` 打头、都是 base64、长度几乎一样。`authorized_keys` 只认「用户公钥」，我把「服务器主机密钥」塞进去，服务器当然不认——**我的钥匙从头到尾都是好的，是给错了东西**。

## 背景

给 `43.153.148.187`（OpenCloudOS 9）部署 PDF 转图片服务，需要 SSH 登录。第一次连接就失败：

```
root@43.153.148.187: Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password).
```

## 我犯的错：从「检查服务器」的输出里捞了一把钥匙

排查 SSH 授权时，我跑了一条命令查本机 SSH 相关文件（`cat ~/.ssh/config`、`ssh-keygen -F 43.153.148.187`、`ls ~/.ssh/`）。其中 `ssh-keygen -F` 的输出里有这么一行：

```
# Host 43.153.148.187 found: line 8
43.153.148.187 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAOiG0UvufWc+YUTSyDGmtMZ+nphEyr/8yH6ocK4414l
```

这是 `known_hosts` 里**服务器的主机密钥**。我当时的思路是「这是服务器认得的钥匙，那就是我的钥匙」，于是把它当成「我的公钥」给用户，让他贴进服务器 `~/.ssh/authorized_keys`。在 12:42、13:25、14:06 三个时间点，我连续三遍给了同一串错误的「公钥」，用户照做，连接依旧失败。

**为什么没一眼看出来？** `ssh-ed25519` 用户公钥和 `ssh-ed25519` 主机密钥：

1. 前缀一样（都是 `ssh-ed25519` + 空格 + base64）
2. base64 长度几乎一样（ED25519 公钥都是 32 字节）
3. 开头几个字符还特别像（`AAAAC3NzaC1lZDI1NTE5AAAAI...`）

只有算指纹才能分。`ssh-keygen -lf` 给出 `SHA256:xxx`（真实输出，这次重跑的）：

```
=== 用户公钥指纹 ===
256 SHA256:43aqD/YyF9gZWcd2cQKbjpbhOA6DwEKgXgkD2/0J+Bw 阿里云云效 (ED25519)

=== 主机密钥指纹 ===
256 SHA256:jr94bFk/4Vv9dRVWUuTw9/b/PE6iFh+WWgaasVUvsyw 43.153.148.187 (ED25519)
```

指纹完全不同：我发出去那串的指纹是 `jr94bFk/...`（主机密钥），我自己钥匙的指纹是 `43aqD/Yy...`（用户公钥）。

## 为什么「用户跑了命令」还是失败

服务器 `authorized_keys` 里多了一行**主机密钥**，但主机密钥永远不可能让服务器认出我的用户私钥。

SSH 握手时，客户端用 `~/.ssh/id_ed25519` 私钥签名挑战，服务器拿 authorized_keys 里每行去验签。我的私钥对应公钥 `43aqD/Yy...`，服务器手里只有 `jr94bFk/...`（主机密钥），对不上，于是：

```
debug1: Offering public key: C:\Users\aww\.ssh\id_ed25519 ED25519 SHA256:43aqD/YyF9gZWcd2cQKbjpbhOA6DwEKgXgkD2/0J+Bw explicit
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password
root@43.153.148.187: Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password).
```

注意 `Offering public key` 那行：**客户端一直在拿正确的那把钥匙（指纹 `43aqD/Yy...`）敲门**，是服务器不认。问题不在客户端，在服务器 `authorized_keys` 里躺着的是主机密钥。

## 真正的修复

16:31 我才 `cat ~/.ssh/id_ed25519.pub` 看到真实公钥，意识到「我给的几串都不是它」。修复两步：

1. 删掉 `authorized_keys` 里错误的那行；
2. 把真实用户公钥 `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINIuG/Pv043QvdgnM/NSopD/rNAu5pqs75BWPd9+Er4V` 加进去。

然后连接成功：`CONNECTED / root / Linux VM-0-4-opencloudos ...`。

## 复盘：这条经验通用在哪

这个坑不只在 SSH。本质是：**两种东西长得一样，语义完全不同，而工具输出不区分它们**。

1. **`known_hosts` 里的 Host Key ≠ `id_ed25519.pub` 里的 User Public Key。** 前者是「这台服务器的指纹」，后者是「这台机器的身份」。两者都 `ssh-ed25519` 开头、都像一段 base64。**给 authorized_keys 用的必须是 User Public Key。**
2. **`ssh-keygen -F <host>` 输出的是主机密钥，不是你的身份。** 很多人跑这条命令「检查服务器」，看到 `ssh-ed25519 ...` 就当成自己的公钥——这是本坑的直接来源。
3. **凡是「让用户贴进 authorized_keys 的东西」，先 `ssh-keygen -lf` 算指纹确认身份，再发。** 别凭「看起来像」就发。
4. **「Permission denied」不一定是钥匙坏了，可能是钥匙给错了。** 排查顺序：先 `cat ~/.ssh/id_ed25519.pub` 看自己真实的公钥，再 `ssh -v` 看客户端 Offering 的是哪把、指纹是什么，最后才怀疑服务器端。

更一般地：**别让人类抄 base64，也别让 agent 从「长得像」的上下文里捞 base64。** 长字符串必须走机器通道（`ssh-copy-id`），或先算指纹再传——指纹短、可读、能核对。
