---
title: "我改了 build.gradle.kts，Flutter APK 却一点没变小：因为它每次构建都在清空 abiFilters"
date: 2026-12-18 15:00:00
type: tech
permalink: /2026/12/18/flutter-abi-filters-silently-cleared/
tags:
  - Flutter
  - Android
  - Gradle
  - 打包
  - 排障
categories:
  - 技术分享
description: "把 abiFilters 改成只保留 arm64-v8a，release 包该从 54MB 降到 18MB，结果它静默失效，还顺手把我的 x86_64 模拟器废了。读 Flutter Gradle 插件源码才发现：它每次构建都在无条件清空你写的 abiFilters，而唯一的逃生舱是一个默认 false 的隐藏开关。两个配置必须成对改。"
---

## 一句话结论

**在 Flutter 里配置 `abiFilters`，你写的东西默认不会被执行。** Flutter 的 Gradle 插件在每次构建时都会无条件清空 `abiFilters` 并重设成三个架构，而且**不报错、不警告、退出码照样是 0**。

我这次踩完才确认两件事：

1. `abiFilters` 只有一种可靠写法——和 `gradle.properties` 里的 `disable-abi-filtering=true` **成对出现**。
2. 这个坑的杀伤力不在「构建失败」，而在**构建成功**：你拿到的只是一个 3 倍体积的「假 release 包」。

## 场景：宠物脑电头带的上架包

这个项目是给宠物脑电头带（EEG headband）做的配套 App，Flutter 单代码库，要出 iOS / Android 双端包，产品面向北美商用——所以包体积和权限清单都过不了「差不多就行」这一关。

上架包我定的目标是单架构。理由很直接：这个项目**没有任何地方用到需要 arm32 的三方库**，`arm64-v8a` 一个就够。x86_64 那部分只会拖累下载体积，而 Android 上的 arm64 设备已经占绝大多数。

于是很自然地写了最教科书的写法：

```kotlin
android {
    defaultConfig {
        versionName = flutter.versionName

        ndk {
            abiFilters.clear()
            abiFilters.add("arm64-v8a")
        }
    }
}
```

```text
app-release.apk  54MB
```

配置生效了吗？生效了。它被**清空**了。

## 第一次误判：以为 `--target-platform` 生效了

先说一个我自己犯的错误，因为它决定了后面所有弯路。

我第一轮用的是命令行参数 `--target-platform android-arm64`，然后用 `aapt2` 查了产物架构，输出只有一个 `arm64-v8a`，体积 18.3MB。我当时的结论是「生效了」，写进了交付总结。

这个结论**是错的**。它成立只是因为 `abiFilters` 恰好写在了 `defaultConfig` 里，而那一刻插件的行为恰好让我看到的结果是单架构。我没有验证「这个开关是不是真的在起作用」，只验证了「这一份产物长什么样」。

后面我挪了配置位置，同一个包从 18.3MB 变成 51.8MB，才被迫回头查。

## 真正的失败模式：三种写法，全部静默失效

我把 `abiFilters` 试过的位置，全在这里。三种都静默失效——**构建成功、退出码 0、APK 正常产出**，只是架构多了。

| 写法 | 结果 |
|---|---|
| `defaultConfig { ndk { abiFilters.add(...) } }` | 被清空 |
| `buildTypes.release { ndk { abiFilters.add(...) } }` | 被清空，体积 18.3 → 51.8MB |
| `flutter build apk --target-platform android-arm64` | 只影响产物，不回写配置 |

第三种尤其值得单独说。它确实能把这一份 APK 变成单架构，但它**不修改你的 Gradle 配置**。也就是说你每次都得记得加这个参数，一旦哪天忘了，产物就悄悄退回三架构，而你的 CI 不会有任何红色。

## 根因：插件源码里那句无条件 `clear()`

不再猜，直接读 Flutter SDK 源码。路径在 `packages/flutter_tools/gradle/src/main/kotlin/FlutterPlugin.kt`，第 591-601 行：

```kotlin
private fun configureAbiWithoutSplits(
    projectToAddTasksTo: Project,
    extension: ApplicationExtension
) {
    if (!FlutterPluginUtils.shouldProjectDisableAbiFiltering(projectToAddTasksTo)) {
        extension.defaultConfig.ndk {
            abiFilters.clear()
            abiFilters.addAll(PLATFORM_ABI_LIST)
        }
    }
}
```

两行核心：

```kotlin
abiFilters.clear()                    // 把你写的全删掉
abiFilters.addAll(PLATFORM_ABI_LIST)  // 重设成插件自己的清单
```

而 `PLATFORM_ABI_LIST` 在 `FlutterPluginConstants.kt:60`：

```kotlin
@JvmStatic val PLATFORM_ABI_LIST: List<String> =
    DEFAULT_PLATFORMS.map { platform ->
        PLATFORM_ARCH_MAP[platform] ?: throw GradleException("Invalid platform: $platform")
    }
```

`DEFAULT_PLATFORMS` 是 arm32 + arm64 + x86_64，正好对上我 APK 里那三个 `.so` 目录。

**注意那个 `if`。** 它是整段里唯一的出口，而判定条件在 `FlutterPluginUtils.kt:312`：

```kotlin
internal fun shouldProjectDisableAbiFiltering(project: Project): Boolean =
    project.findProperty(PROP_DISABLE_ABI_FILTERING)?.toString()?.toBoolean() ?: false
```

`?: false` ——默认值是 false。也就是说**默认路径永远走 `clear()`**。源码里那行方法注释「Clears existing abi configuration and sets ABI's supported by flutter」说得毫不含糊，可它完全没提「这也会清掉用户自己写的」，更别提任何日志。

顺带一提：`FlutterPlugin.kt:581-583` 的注释写着「If the user has specified abiFilters in their build.gradle file's DefaultConfig, those settings will take precedence over these defaults」——**这个注释是错的**，和 598-599 行的实际行为矛盾。我一开始就被它带偏了。

## 解法：那个默认 false 的隐藏开关

`FlutterPluginUtils.kt:46` 定义了属性名：

```kotlin
internal const val PROP_DISABLE_ABI_FILTERING = "disable-abi-filtering"
```

它被 `project.findProperty(...)` 读取，所以 `android/gradle.properties` 里加一行就能生效：

```properties
disable-abi-filtering=true
```

这一行让插件**跳过** `clear()`，于是你在 `build.gradle.kts` 里写的 `abiFilters` 才真正留了下来。

验证：

```text
app-release.apk  18.3MB  ABIs: ['arm64-v8a']
app-debug.apk     92.2MB  ABIs: ['arm64-v8a']
```

## 但代价：模拟器装不上了

这是我真正后悔的地方。

`disable-abi-filtering` 是**全局开关**，不区分 debug / release。打开它之后，debug 包也只有 arm64，于是：

```text
adb install: INSTALL_FAILED_NO_MATCHING_ABIS
```

x86_64 模拟器直接装不上。而我这个项目有大量调试要在模拟器里跑。

要跑模拟器，就得反过来：注释掉那行属性，**同时**把 `build.gradle.kts` 里的 `ndk { abiFilters }` 块删掉——否则又会回到「只配了配置、没配开关」的失效状态。

我手工切过一次就错了：开了 `disable-abi-filtering` 却把 `abiFilters` 删了，release 包又变回 54MB。所以写了个脚本强制它们成对切换：

```bash
./scripts/abi-mode.sh emulator   # 3 架构，供 x86_64 模拟器
./scripts/abi-mode.sh release    # 单 arm64，约 18MB 上架包
./scripts/abi-mode.sh status     # 查当前模式
```

脚本的关键不是那两个 `sed`，而是 `status` 子命令——它同时读两个文件、把当前模式讲清楚，还顺带提醒副作用：

```text
gradle.properties:  disable-abi-filtering=true  （已启用）
build.gradle.kts:   abiFilters = [arm64-v8a]

当前模式：上架（单 arm64）→ 模拟器装不上
```

## 一个必须改观念的点：产物本身证明不了配置生效

这次最大的收获不是那行属性，而是我意识到自己之前的验证方式是失效的。

只看 APK 体积和 `aapt2` 输出，**无法区分**「我的配置在生效」和「我碰巧得到一个单架构包」。后者在多种情况下都能发生，而构建不会告诉你区别。

可靠的验证是**双向的**：

1. 打开开关 → 体积应降到 18.3MB
2. 故意挪动配置位置 → 体积应回到 51.8MB / 54MB

只有两个方向都得到预期，才能说这个配置是**因果性**的，而不是巧合。我第一轮只做了 1，就把结论写成了事实。

## 收尾状态

- `flutter analyze`：**0 issues**
- `flutter test`：**35 个全过**（含 3 个针对并发写盘的回归测试）
- `app-release.apk`：**18.3MB**，`ABIs: ['arm64-v8a']`
- `app-debug.apk`：**92.2MB**，`ABIs: ['arm64-v8a']`

同一个项目两天前还发过一篇关于 BLE 插件许可证的排障，这次是打包层的。同一个项目能在两天里贡献两个「静默失效」类型的坑，说明这类问题的共性是：**构建工具不报错，只默默给你一份错误的产物。** 遇到体积、架构、权限这类「产物级」结论，别相信退出码。
