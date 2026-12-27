# OMNI 客户端版本与架构说明

## 两个版本

| 文件 | 适用系统 | minSdk | targetSdk | 签名 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `omni_legacy_api21.apk` | Android 5.0 – 7.1（老系统） | 21 | 21 | v1 + v2 | 兼容旧版 ART / Dalvik、旧版 WebView，适合 MD21/J20 等老机 |
| `omni_modern_api34.apk` | Android 8.0 – 16（新系统） | 26 | 34 | v1 + v2 | 面向新版 Android，适配新 WebView、深色模式与全面屏 |

`omni_modules.apk` 为默认入口，与 `omni_legacy_api21.apk` 相同，保证老链接可用。

## CPU 架构覆盖

两个版本均为纯 DEX（Java 字节码）实现，不包含任何 ABI 专属 `.so` 原生库，因此单个安装包同时兼容以下全部架构：

- **32 位 ARM**：`armeabi-v7a`（ARMv7 / ARM32）
- **64 位 ARM**：`arm64-v8a`（ARM64 / AArch64）
- **32 位 x86**：`x86`（Intel / AMD 32 位）
- **64 位 x86**：`x86_64`（Intel / AMD 64 位）

无需按芯片分别下载：Android 系统在安装与运行时会自动按设备 ABI 执行同一份 DEX 字节码。原生桥接不依赖 JNI，采用 `Bridge.run()` 调用 `/system/bin/sh` 完成下载与索引同步，因此在 32 位与 64 位系统上行为一致。

## 校验

安装包均使用同一自签名证书（CN=XposedCN）完成 JAR v1 与 APK Signature Scheme v2 双签名；v2 签名块摘要与 RSA 签名已逐项校验通过。
