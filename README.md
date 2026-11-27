# LifeFlow · PICO VibeLab Android Project

LifeFlow is an immersive ecology experience for PICO, with forest, grassland,
desert, coast, Antarctic, coral and cave ecosystems. This repository contains the exported Android
Gradle project, including precompiled ARM64 IL2CPP libraries and Unity assets.
All eight enabled Unity scenes are included, starting with `Life.unity`.

The project was prepared according to the
[PICO VibeLab requirements](https://developer-cn.picoxr.com/document/distribute/pico-vibelab-requirements/).
The Gradle project root is the repository root.

## Build configuration

| Setting | Value |
| --- | --- |
| Unity | 6000.6.3f1 |
| Unity export template | 26 |
| Backend / ABI | IL2CPP / arm64-v8a |
| Package | com.ShiliuStudio.LifeFlow |
| Version | 0.1.0 (1) |
| compileSdk / targetSdk / minSdk | 36 / 36 / 26 |
| Gradle / Android Gradle Plugin | 9.3.1 / 9.1.1 |
| JDK / NDK / CMake | 17 / 27.2.12479018 (r27c) / 3.22.1 |
| Application module | launcher |
| Additional module | unityLibrary:xrmanifest.androidlib |

## Local build

Use the Unity Android toolchain declared in `gradle.properties`.
Set `JAVA_HOME`, `ANDROID_HOME` and `ANDROID_SDK_ROOT` to those toolchain
directories. With Gradle 9.3.1 available, run:

```sh
gradle :launcher:assembleRelease --console=plain --no-daemon
```

The Unity export includes the original `gradle/` wrapper configuration,
but does not include a `gradlew` launcher. An installed Gradle 9.3.1 or
Unity's bundled Gradle launcher can be used.

The `buildIl2Cpp` task retains its original body and is disabled.
`libil2cpp.so` was compiled using the declared Unity NDK, and the
generated C++ intermediate project has been removed. CMake builds
the GameActivity glue (`libgame.so`) and includes the NDK C++ runtime.

## Validation performed

- Forced a real `:unityLibrary:buildIl2Cpp --rerun` build.
- Built `:launcher:assembleRelease` before and after cleanup.
- Final clean build succeeded with `buildIl2Cpp SKIPPED`.
- Checked all 16 APK native libraries as ELF64 AArch64.
- Checked IL2CPP Android note: r27c / build 12479018.
- Compared the complete native library set and SHA-256 hashes between both APKs.
- APK ZIP alignment passed `zipalign -c -P 16 -v 4`.
- 10/16 libraries have LOAD alignment of at least 16 KiB.
- Verified the merged APK contains `pvr.app.type=vr` and
  `pvr.display.orientation=180`.

`.vibelab-prebuilt.json` uses the official `il2cpp-prebuild-v6` schema and
records every submitted `jniLibs/arm64-v8a/*.so` and the metadata hash.
APK outputs, intermediate build folders, generated IL2CPP C++ files,
`local.properties` and signing keys are excluded.

## Compatibility notes

Native plugin dependencies include PICO OpenXR, Unity OpenXR and Steam Audio.
Page size policy is `warn`: libraries with alignment below 16 KiB are recorded
below. ZIP alignment does not prove runtime compatibility on a 16 KiB device.

- `libCameraRenderingPlugin.so`: LOAD 0x1000, 0x1000, 0x1000, AAR: CameraRenderingPlugin.aar.
- `libPICO_TOBAPI.so`: LOAD 0x1000, 0x1000, 0x1000, AAR: tob_api-release.aar.
- `libopenxr_loader.so`: LOAD 0x1000, 0x1000, jniLibs plugin.
- `libopenxr_pico.so`: LOAD 0x1000, 0x1000, 0x1000, jniLibs plugin.
- `libpvrcapturelib.so`: LOAD 0x1000, 0x1000, 0x1000, AAR: capturelib-0.0.7.aar.
- `libpxrplatformloader.so`: LOAD 0x1000, 0x1000, jniLibs plugin.

Local validation does not establish a successful PICO cloud build or headset
runtime validation. Those checks remain to be performed on the platform/device.
Local Unity installation paths in `gradle.properties` are intentionally
preserved; PICO replaces these paths during its build.

## Submit to VibeLab

Use this public repository URL and the full 40-character Git commit ID.
The platform builds and signs the APK; do not submit a standalone APK or the
Unity source project as the build input. Submit a new commit for each update.
