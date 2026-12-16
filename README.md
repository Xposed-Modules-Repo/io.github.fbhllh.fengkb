<h1 align="center">📖 FengKB</h1>

<p align="center">
  <strong>一款面向拷贝漫画的轻量级 Xposed 模块</strong>
  <br>
  去除应用内广告干扰，提供更纯净的漫画阅读体验。
</p>

<p align="center">
  <a href="https://github.com/Fbhllh/FengKB-Release/releases">
    <strong>立即下载</strong>
  </a>
  ·
  <a href="https://github.com/Fbhllh/FengKB-Release">
    <strong>版本发布与更新</strong>
  </a>
</p>

---

## ✨ 功能特性

### 🚫 广告净化

专注于消除阅读过程中的广告干扰：

- 去除应用内各类广告，还原清爽纯净的阅读环境。

> 💡 架构说明与 Xposed 能力边界

拷贝漫画主体采用 **Flutter** 开发，其界面与逻辑由 Dart 编写并 AOT 编译进 `libapp.so`（通过 Skia 自绘渲染，不走 Android View 控件体系），网络请求走原生 socket/BoringSSL（不经过 Java 网络层），且应用带有加固保护。

因此，基于 Java/ART 层 Hook 的 Xposed 能够触达的边界主要是 **Flutter ↔ 原生 Java 的交界层**（如 `MethodChannel`、`PlatformView`、原生广告 SDK、`Activity`、`WebView`）

---

## 📱 兼容性

| 项目 | 支持情况 |
| :--- | :--- |
| 目标应用 | 拷贝漫画 |
| 目标应用包名 | `com.copymanga.app` |
| 适配宿主版本 | `3.1.1` |
| 模块包名 | `io.github.fbhllh.fengkb` |
| Hook 框架 | LSPosed |
| Xposed API | 101–102 |
| 最低 Android 版本 | Android 8.0（API 26） |

> ⚠️ 目标应用后续版本可能发生变化，部分功能的兼容性需要重新验证。

---

## 📥 下载与安装

### 下载

前往 [Releases 页面](https://github.com/Fbhllh/FengKB-Release/releases)，下载最新版本的 FengKB APK。

### 安装与启用

1. 下载并安装 FengKB APK。
2. 确保设备已配置 LSPosed 运行环境。
3. 在管理器中启用 FengKB 模块。
4. 将拷贝漫画添加到模块作用域。
5. 重新启动拷贝漫画，使模块配置生效。

---

## 📝 更新日志

### v1.0.0

- 首个正式版本发布，适配拷贝漫画 `3.1.1` 版本。
- 提供应用内广告去除功能。

完整版本更新记录请前往 [Releases](https://github.com/Fbhllh/FengKB-Release/releases) 页面查看。

**当前正式版本：`v1.0.0`**

---

## 🔒 项目说明

本仓库是 FengKB 的公开发行仓库，主要用于发布已构建的 APK、版本更新信息及项目使用说明。

完整开发源码存放于独立的私人仓库，不在此公开。

---

<p align="center">
  <strong>📖 FengKB</strong>
  <br>
  Made with care by <a href="https://github.com/Fbhllh">Fbhllh</a>.
</p>
