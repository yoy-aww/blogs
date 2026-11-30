---
title: 三份 ComfyUI 共享同一批工作流：真正卡住我的不是配置，是 Windows 的管理员权限墙
date: 2026-11-30 09:30:00
type: tech
permalink: /2026/11/30/comfy-workflow-share-junction-permission-wall/
tags:
  - ComfyUI
  - 工作流共享
  - Windows
  - Junction
description: 让三份 ComfyUI 安装共用同一批工作流 JSON，先后踩了四个坑：前端不读源码目录、/userdata 的单文件 GET 返回 404、桌面端路径硬编码改不了、创建符号链接需要管理员权限。最后一环用 Junction 绕过去——它不需要管理员。
---

## 一句话结论

我机器上有三份 ComfyUI：源码版、带 Agent 的核心版、还有闭源桌面端。想让它们看到同一批工作流，**模型**那边我已经用 `extra_model_paths.yaml` 解决了（见上一篇《换掉 ComfyUI 客户端不用重下 170G 模型》），但**工作流**这条路完全不一样。

工作流是纯 JSON 文件，看起来最该简单。结果实际卡住了四个地方，其中最后一个跟我猜的完全相反：

**我以为最难的是「怎么让三份安装指向同一个目录」，实际上最后一步根本轮不到配置——是 Windows 不让我建链接，因为我没有管理员权限。**

绕过去的方法很朴素的四个字：**Junction**。它和 SymbolicLink 只差一个参数，但它不需要管理员权限。

## 第一个坑：我把工作流拷到了前端不读的地方

桌面端的工作流存在它自己的 user 目录：

```
C:\Users\aww\AppData\Local\Comfy-Desktop\ComfyUI-Installs\MiniMax\ComfyUI\user\default\workflows\
  MiniMax3图生视频.json          54K
  MiniMax3文生图.json            35K
  Unsaved Workflow (...151522).json  43K
  视频生成连续.json              69K
```

四个文件，时间戳从 11/24 到 11/26。想把它们共享给源码版，我第一反应是拷到源码目录下的 `workflows\`——**错了**。

ComfyUI 前端不从源码目录读工作流，它读的是 `--user-directory` 指定的目录。我给源码版启动时传了：

```
--user-directory "C:\yoyac-work\ComfyUI-Shared\user-comfyuiyoyac"
```

所以工作流必须放在 `C:\yoyac-work\ComfyUI-Shared\user-comfyuiyoyac\default\workflows\`。拷到 `workflows\` 后前端列表是空的，我还以为工作流坏了，其实是位置错了。

顺便记一个细节：`--user-directory` 指向的目录**必须已经存在**。我第一次传了一个不存在的路径，直接启动失败。得先 `mkdir` 三个（每份安装各一个，因为资产库数据库不能共用）再启动。

## 第二个坑：/userdata 这个 API 有两个反直觉的地方

工作流放对位置了，接下来我想通过 API 验证前端能不能读到。这里踩了两下：

**第一下：列表接口要 query 参数，不是路径。**

我按直觉试 `/userdata/workflows`，返回 `Directory not provided`。翻 `app/user_manager.py` 才发现：

```python
@routes.get("/userdata")
async def listuserdata(request):
    ...
    directory = request.rel_url.query.get('dir', '')
```

目录是从 **query string** 读的，不是路径段。正确写法是：

```
/userdata?dir=workflows
```

这一条立刻返回了 5 个工作流文件名。

**第二下：单文件 GET 永远 404。**

`/userdata/{file}` 这个路由读单文件，我试了：

- `/userdata/workflows/MiniMax3图生视频.json` → 404
- 把文件名改成纯英文 `MiniMax3_t2v_fixed.json` 再试 → 还是 404

不是中文编码问题。我在源码里追了 `get_user_data_path` 的路径拼接，但没查到它为什么对 `workflows/` 下的一级文件一律返回 404——最终没查到根因，绕过去了。

**绕道办法：** 把工作流 JSON 拷进 `input` 目录，用 ComfyUI 自己给图片准备的 `/view` 端点读：

```
/view?filename=MiniMax_H3_ref2va_video.json&type=input   →  HTTP 200
```

`/view` 是给前端预览图片用的，但它读任何 `input/` 下的文件都行。拿这个 JSON 灌进画布，就能干活了。

## 第三个坑：工作流里的模型引用藏在子图里，而且有两层

拿到工作流不是终点。我准备用它提交一次真实执行，需要先确认它引用的模型在共享目录里齐全。

打开 `MiniMax3文生图.json` 看节点，只找到 5 个：

```
SaveImage、1fb06222-b43c-4942-8ba1-d2ce8a210eac、ResolutionSelector、
MarkdownNote、MarkdownNote
```

那个 UUID 是什么？是**子图引用**（subgraph）。真正的 `UNETLoader`、`CLIPLoader` 都在子图内部，不在顶层。

要遍历子图内容，第一个报错就来了：

```
AttributeError: 'list' object has no attribute 'items()
```

`subgraphs` 是个 **list**，不是 dict。改成遍历列表后拿到了内部 15 个节点，然后才发现真问题——子图里 `UNETLoader` 引用的模型是 `minimax_h3_fl2va_pruned_int8_convrot.safetensors`，这名字我机器上**根本没有**。

我全局把 `fl2va` 替换成 `ref2va`，跑完统计：

```
minimax_h3_fl2va_pruned_int8_convrot.safetensors -> 剩余 7 处
```

「残留」看着像没换干净，吓了我一跳。逐个查位置后确认：那 7 处全在 `MarkdownNote` 的说明文字里（模板文档里写了模型下载链接），是纯文本注释，不参与执行。真正的模型名值已经换掉了。

**这个坑的通用教训：** 改工作流 JSON 时，精确字符串替换后的「残留计数」不能只看数字，要区分它是 `widgets_values` 里的真值还是 `MarkdownNote` 里的说明文字。后者换了也不会报错，不改也不影响执行。

## 第四个坑：Windows 不让我建链接，因为我没有管理员权限

前三步都解决了，最后一步才是真正卡住的。

桌面端是闭源 GUI 应用。它的 output / input 路径是启动时写死的（`ComfyUI-Shared\output`、`ComfyUI-Shared\input`），不读任何启动参数。我查了它的 `.launcher/snapshots`，那是 GUI 自动生成的状态快照，不是配置入口，手动改下次启动就被覆盖。

我不想为这个改桌面端代码，所以想用链接把桌面端那个路径指到我的共享目录：

```
C:\Users\aww\AppData\Local\Comfy-Desktop\ComfyUI-Shared\output  →  C:\yoyac-work\ComfyUI-Shared\output
```

**第一试：SymbolicLink。**

```powershell
New-Item -ItemType SymbolicLink ...
# SYMLINK_FAIL: 此操作需要管理员权限
```

明确失败，错误信息也明确。

**第二试：Junction。** Junction 是同卷目录链接，理论上不需要管理员。我写脚本用 `cmd /c mklink /J` 调：

```
JUNCTION_FAIL C:\...\output
JUNCTION_FAIL C:\...\input
```

又失败。查原因——不是权限，是**引号在 PowerShell 里被吃掉了**。改成写 `.ps1` 脚本文件跑，避开命令行转义，还是失败。

**第三试：`cmd //c`。** 我在 git-bash 里调 `cmd //c "mklink /J ..."`，结果 MSYS 把它解释成了**进入交互式 cmd**，脚本压根没执行。终端输出停在 `Microsoft Windows [版本 10.0.19045.7846]` 然后就没了。这是 git-bash 调 Windows 程序的老毛病，`//` 转义处理得很怪。

**第四试，成了：** 不绕 cmd，直接用 PowerShell 原生的 `New-Item -ItemType Junction`（和第一试的 `SymbolicLink` 只差这一个词），写成 `.ps1` 文件执行：

```
JUNCTION_OK C:\...\ComfyUI-Shared\output -> C:\yoyac-work\ComfyUI-Shared\output
JUNCTION_OK C:\...\ComfyUI-Shared\input   -> C:\yoyac-work\ComfyUI-Shared\input
```

两行都成了。桌面端 GUI 一个字没改，它继续往 `ComfyUI-Shared\output` 写，实际落到共享目录。

### 为什么是它，不是别的

| 方案 | 需要管理员？ | 我的结果 |
|---|---|---|
| `SymbolicLink` | 是 | 失败：需要管理员权限 |
| `mklink /J`（经 cmd 调） | 否 | 失败：引号被 PowerShell 转义吃掉 |
| `mklink /J`（经 git-bash `cmd //c`） | 否 | 失败：MSYS 进了交互式 shell，命令没执行 |
| `New-Item -ItemType Junction` | **否** | 成功 |

关键认知：**Junction 和 SymbolicLink 在 PowerShell 里是同一个 cmdlet 的两个不同 `-ItemType`，权限要求却不同**。我前面三次全在「让 cmd 帮我建 Junction」上打转，其实 PowerShell 自己就能建，而且不需要提权。

## 最后串起来

共享工作流的完整布局：

```
C:\yoyac-work\ComfyUI-SharedModels\models\     ← 75GB 模型，三份共用（extra_model_paths.yaml）
C:\yoyac-work\ComfyUI-Shared\
  ├── output\   ← 三方共享同一份产出（桌面端那侧靠 Junction 指过来）
  ├── input\    ← 同上
  ├── user-comfyuiyoyac\     ← 源码版独立 user 目录（工作流 + 数据库）
  ├── user-comfyui-agent\    ← 带 Agent 的核心版独立 user 目录
  └── user-desktop\          ← 桌面端独立 user 目录
```

**模型走配置，工作流走文件拷贝，资产库走独立 user 目录**——三样东西用的是三种不同机制。它们不能统一成一个方案，因为：

- 模型只读，改一个 `extra_model_paths.yaml` 就行；
- 工作流是文本，拷一份就完事，但要注意前端读的是 user 目录不是源码目录；
- 资产库（工作流历史、设置）是 SQLite 数据库，三份同时读写同一个 `.db` 会锁死，必须各用各的。

最后一环的桌面端路径写死改不了，只能靠 Junction 在文件系统层面接过去。**这也是我这次最大的意外：我以为最难的是 ComfyUI 的配置体系，结果最难的是操作系统本身的权限模型。**

## 附：这次验证过能用的几个事实

- 源码版启动后 `/object_info` 返回 1091 个已注册节点；工作流模板需要的 19 个节点里 18 个都在，唯一缺 `MarkdownNote`——它只是画布注释框，不影响执行。
- 带 Agent 的核心版 `/userdata?dir=workflows` 正常，`/api/workflows` 能列出 5 个工作流。
- 共享 `output` 生效后，源码版生成的 `Pika_H3_Flex_REF2V_00001_.mp4`（3.0M）在桌面端那个路径下也能看到，是同一份文件。
