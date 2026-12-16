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

- **广告方法通道拦截**：精准拦截 `yf_ads_plugin` 的 `initAdsSDK`、`requestSplashAd`、`requestInteractionAd` 等广告请求通道。
- **广告 PlatformView 清除**：Hook `flutter/platform_views` 注册，针对 `com.copymanga.plugins/ads` 开头的 `viewType`（如 `adsSplashUtil`、`adsDialogUtil`、`adsBanner*`）返回 `0×0` 空视图，阻止原生广告 View 渲染。
- **广告 Activity 兜底**：广告 SDK 展示页 `onCreate` 后执行 `finish()` 兜底关闭。

> 💡 其余功能由于宿主软件架构原因暂未开发，敬请期待后续版本进展。

---

## 🔍 架构说明与 Xposed 能力边界

拷贝漫画主体采用 **Flutter** 开发，其界面与逻辑由 Dart 编写并 AOT 编译进 `libapp.so`（通过 Skia 自绘渲染，不走 Android View 控件体系），网络请求走原生 socket/BoringSSL（不经过 Java 网络层），且应用带有加固保护。

因此，基于 Java/ART 层 Hook 的 Xposed 能够触达的边界主要是 **Flutter ↔ 原生 Java 的交界层**（如 `MethodChannel`、`PlatformView`、原生广告 SDK、`Activity`、`WebView`）。

| 功能 / 场景 | Xposed 能否实现 | 原因说明 |
| :--- | :---: | :--- |
| 开屏 / 插屏 / 横幅广告（原生 SDK / PlatformView） | ✅ 能 | 落点在 Java 层（通道 + PlatformView + Activity） |
| 网址弹窗 / 公告弹窗移除 | ❌ 不能 | Dart 自绘 Dialog，且公告与配置由 Dart 侧直接请求，不走对应 Java 通道 |
| 底栏 / 顶栏 Tab 自定义精简 | ❌ 不能 | 纯 Dart 自绘结合服务端配置（如 `system/config`、`homeIndex2`）驱动 |
| 个人界面项精简 | ❌ 不能 | 同上，由 Dart 渲染与数据驱动 |
| 首页非广告 SDK 运营横幅 | ❌ 不能 | 若为 Dart/接口渲染则无法通过 Java 层处理（原生广告横幅已在 PlatformView 层清掉） |
| 开屏「广告加载中」灰字完全隐藏 / 绝对不闪 | ❌ 不能（仅可加速结束） | Loading 界面由 Dart 绘制；拦截广告请求可使其尽快结束，但无法从 Java 层直接移除该 Dart UI |
| 改写 Dart 接口响应（`system/config`、`homeIndex2`、`adopr`） | ❌ 不能 | Dart 走原生 socket，Java 网络层 Hook 无法拦截 |
| 任意 Flutter Widget 的显示 / 隐藏 | ❌ 不能 | Flutter 渲染至 Skia Surface，非 Android View 树（`PlatformView` / `WebView` 除外） |
| 下载次数「不消耗」 | ❌ 不能 | 次数由服务端按账号扣减，客户端修改数值无效 |

> 📌 **非 Xposed 补充思路**：若涉及数据驱动的公告/横幅/Tab 或纯 Dart 自绘 UI 修改，通常需结合代理改写接口响应（如 `system/config`、`homeIndex2`、`adopr`）或使用 Frida 针对 Dart 层进行 Hook。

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

### v1.1.0

#### 新增与增强

- **广告 PlatformView 置空**：拦截 `flutter/platform_views` 中 `com.copymanga.plugins/ads` 相关视图并直接返回空视图，从原生视图层避免广告渲染。
- **精准广告通道拦截**：结合真机探测确认 `yf_ads_plugin` 广告方法通道（`initAdsSDK`、`requestSplashAd`、`requestInteractionAd`），提升拦截精准度。
- **加载时机覆盖优化**：覆盖 `ClassLoader.loadClass`、`attachBaseContext`、`Application.onCreate` 与 `onPackageReady`，适配 Flutter 引擎初始化阶段的动态类加载时机。
- **规范化打包与诊断辅助**：采用官方 `aapt2` 构建资源与清单，并配套提供 `FengKBProbe` 探测辅助能力，便于排查方法通道与视图落点。

### v1.0.0

- 首个正式版本发布，适配拷贝漫画 `3.1.1` 版本。
- 提供应用内广告去除功能。

完整版本更新记录请前往 [Releases](https://github.com/Fbhllh/FengKB-Release/releases) 页面查看。

**当前正式版本：`v1.1.0`**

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
