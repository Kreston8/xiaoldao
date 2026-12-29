<div align="center">

# 小灵岛 · xiaoldao

**Android 通知岛：屏幕顶部一颗黑色胶囊，桌面一颗常驻小药丸。**

纯 Java 实现 · 两个悬浮窗 · 无 WebView · 无账号 · 无统计

[![Version](https://img.shields.io/badge/release-v2.25.14-a83c1c)](https://github.com/Kreston8/xiaoldao/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-2f5d50)](#安装)
[![License](https://img.shields.io/badge/license-MIT-6b6c66)](LICENSE)

**官网** [xiaoldao.kreston8.xyz](https://xiaoldao.kreston8.xyz/) · **下载 APK** [GitHub Releases](https://github.com/Kreston8/xiaoldao/releases/latest) · **中文说明** [README.zh.md](README.zh.md)

![小灵岛官网预览](docs/assets/og.jpg)

</div>

---

## 上线发布

小灵岛已公开发布，当前版本 **v2.25.14**（`minSdk 26`，Android 8.0+），单文件通用 APK，无需 Root、无需 Google Play、无需注册账号。

| 入口 | 地址 |
| --- | --- |
| 官网与文档 | https://xiaoldao.kreston8.xyz/ |
| 最新安装包 | https://github.com/Kreston8/xiaoldao/releases/latest |
| 源码 | https://github.com/Kreston8/xiaoldao |
| 权限与逐项开关说明 | [android/README.md](android/README.md) · [中文](android/README.zh.md) |

持续集成在每次 `android/**` 提交后自动构建并发布新 APK，应用内也支持每小时检查一次 GitHub Releases（默认关闭，可手动开启）。

## 真实运行截图

浅色主题实拍。每张图里只有一颗岛，位置就是它实际绘制的位置：屏幕顶部居中，紧贴状态栏下沿（`statusBarHeight − 2dp`）。

| 「岛」主页（预览效果） | 取件码卡片 |
| --- | --- |
| ![小灵岛运行状态](docs/assets/shot-island.jpg) | ![取件码卡片](docs/assets/shot-cards.jpg) |

| 外卖进度 | 音乐歌词 | 桌面常驻小药丸 |
| --- | --- | --- |
| ![外卖进度卡片](docs/assets/shot-food.jpg) | ![音乐歌词条](docs/assets/shot-music.jpg) | ![桌面常驻小药丸](docs/assets/shot-standby.jpg) |

![权限引导](docs/assets/shot-permissions.jpg)

## 它能做什么

- **消息卡片**：微信、QQ 通知显示联系人头像、发送者与一行内容。
- **取件码**：短信中的 `取件码` / `取货码` / `提货码` 解析为 `驿站名：1-2-3456`，双击只复制码。
- **外卖进度**：美团 / 闪购 / 京东 / 七鲜的送达卡片与倒计时，每个平台独立开关。
- **待办提醒**：来自笔记类应用通知的待办条目，不读取笔记数据库。
- **来电与闹钟**：来电卡片；下一个闹钟响铃前 15 分钟提醒。
- **音乐条**：封面与当前歌词行逐字点亮。
- **桌面常驻小药丸**：天气温度、空气质量 AQI、表情、每日一句、农历节气、屏幕时间与解锁次数，每项可单独开关与调位。
- **手势**：点按打开来源应用、双击复制、左滑永久关闭、上滑切换下一条、长按后上滑隐藏 3 分钟。
- **外观**：8 种深色底色与 0–100% 不透明度，两个悬浮窗同步生效。

## 安装

1. 在 [Releases](https://github.com/Kreston8/xiaoldao/releases/latest) 下载最新的 `xiaoldao-*.apk`。
2. 安装（MIUI 会提示允许此来源安装）。
3. 打开应用，按顺序授权：悬浮窗权限、通知使用权；需要对应卡片时再开短信、电话、使用情况访问。
4. MIUI 建议额外设置：应用管理 → 小灵岛 → 权限 → 后台弹出界面开启；省电策略 → 无限制；自启动开启。否则切出应用后胶囊可能无法唤回。

一个通用 APK，无 ABI 拆分、无 native 库。

## 边界与隐私

- 白名单机制：仅放行上述几类卡片，普通通知、验证码与导航不会上岛；不绘制在状态栏之上，锁屏隐藏。
- 卡片仅在桌面显示（来电、闹钟除外）；天气由手填城市提供，不申请定位权限。
- Android 12+ 不向第三方应用提供来电号码；蓝牙耳机电量功能已在 2.16 移除（系统无公开 API）。
- 歌词来自 `music.163.com` 公开接口；天气、地理编码与空气质量来自 Open-Meteo（CC BY 4.0），仅发送手填城市并缓存 30 分钟；版本检查走 `api.github.com`。全部开关关闭时应用不发起任何网络请求，**无埋点、无账号、无广告**。

完整权限清单、开关与限制见 [android/README.md](android/README.md)。

## 从源码构建

```bash
cd android
gradle assembleRelease   # JDK 17 + Android SDK platform 34
```

版本号规则 `2.<batch>.<run>`，`versionCode = 1000 + <run>`，可与早期的 `islandcn` 分支平滑升级。

## 目录结构

```text
android/app/src/main/java/com/kreston8/islandcn/
  IslandService.java    前台服务，管理两个悬浮窗
  IslandView.java       46 dp 胶囊
  StandbyView.java      桌面常驻药丸
  IslandListener.java   通知监听与白名单
  ContentParser.java    取件码 / 外卖 / 通知分类
  Prefs.java / Look.java / Updater.java
.github/workflows/      APK 自动构建与发布
docs/                   GitHub Pages 官网
```

## 商标与版权声明（重要）

本项目为独立的非商业开源作品，与任何手机厂商、系统或音乐平台无隶属、背书或赞助关系：

- 名称「小灵岛 / xiaoldao」及图标、表情均为本项目原创绘制；未复制、描摹或打包任何第三方 App 图标、Logo 或美术资源。
- **「Dynamic Island」「灵动岛」为 Apple Inc. 商标**；MIUI、HyperOS、小米、Redmi、POCO、微信、QQ、美团、京东、网易云音乐等均为各自权利人的商标。这些名称仅用于客观说明兼容性，不代表合作或授权。
- 设计灵感来自 [opencoredev/islandcn](https://github.com/opencoredev/islandcn)（MIT，Copyright © 2026 Leo）；本仓库未包含其源码、素材或文案，Android 端为独立编写的 Java 实现。致谢详见 [NOTICE](NOTICE)。
- 运行截图中的系统界面、应用名称与消息内容归各自权利人所有，仅用于展示本软件功能；截图不含真实个人信息。

## 许可

[MIT](LICENSE) — 自由使用、修改与分发，保留原版权声明即可。
