# LifeFlow · PICO VibeLab Android 工程

这是 LifeFlow 单独用于 VibeLab 云端构建的 Android Gradle 工程。仓库根目录即工程根目录，只有 `launcher` 是 Application 模块。PICO 源工程快照为 `c17fef9d648717a0ea7427a80bcf9b7e52c97b5a`。

本版包含 9 个场景，以 Life 总览为入口，并包含森林、沙漠、海岸、南极、珊瑚礁、草原、洞穴、火山。

| 配置 | 值 |
| --- | --- |
| 包名 | `com.ShiliuStudio.LifeFlow` |
| 版本 | `0.1.0`（`versionCode 1`） |
| Unity | `6000.6.3f1`，导出模板 26 |
| Scripting Backend / ABI | IL2CPP / `arm64-v8a` |
| compileSdk / targetSdk / minSdk | 36 / 36 / 29 |
| Gradle / AGP | 9.3.1 / 9.1.1 |
| Unity 工具链 | JDK 17 / NDK `27.2.12479018`（r27c） |

## 本地终验

使用 Unity 同版本自带工具链。将 `JAVA_HOME`、`ANDROID_HOME` 和 `ANDROID_SDK_ROOT` 指向该 Unity 安装提供的 JDK 和 SDK，然后从仓库根目录运行：

```sh
gradle :launcher:assembleRelease --console=plain --no-daemon
```

上面的 `gradle` 使用 Unity 自带的 9.3.1 或同版 Gradle。Unity 导出不包含 `gradlew`，保留原 `gradle/wrapper/gradle-wrapper.properties`。

构建应显示 `:unityLibrary:buildIl2Cpp SKIPPED`，并且只生成一个 Release APK。`.vibelab-prebuilt.json` 记录了预编译的 `libil2cpp.so`、同次导出的 `global-metadata.dat` 和提交目录中的原生库哈希。Release 保留 Unity 默认的 debug 签名供本地验证，正式 APK 由 VibeLab 签名。

## 更新与提交

1. 下次从 PICO 分支导出到**新的空目录**。Android Build Profile 使用 **Default** 压缩，保留 Unity 的资源分片；Publishing Settings 关闭 **Custom Keystore**；只勾选 `ARM64`，保持 IL2CPP、关闭符号导出。
2. 使用新导出执行 `:unityLibrary:buildIl2Cpp --rerun`，校验后禁用该任务。不要把上一次的 `libil2cpp.so`、资源分片或预编译清单复制到新导出。清理 `local.properties`、IL2CPP 中间产物、缓存、签名材料和 APK，再跑一次 Release 终验。
3. 提交并推送本仓库的新版本后，从仓库根目录执行 `git rev-parse HEAD`。在 VibeLab 填写 `https://github.com/gonghaobb/LifeFlow-Android` 和这个完整 40 位 commit ID。平台拉取该 commit 进行构建和签名。

本次已整理的工作区可以用下面的命令提交：

```sh
git status --short
git add -A
git commit -m "Prepare LifeFlow Android export for PICO VibeLab"
git push origin main
git rev-parse HEAD
```

本地 Release 验证与云端构建、头显启动是不同检查。正式送审前，在平台确认构建成功，并在目标头显确认首帧和主要 XR 交互。

官方依据：[PICO VibeLab Unity 应用的提交要求](https://developer-cn.picoxr.com/document/distribute/pico-vibelab-requirements/)。
