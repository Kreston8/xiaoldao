<p align="center">
  <img src="docs/assets/icon.svg" alt="小灵岛" width="120" />
</p>

<h1 align="center">小灵岛</h1>

<p align="center">一个 Android 通知岛：屏幕顶部一颗黑色胶囊，桌面还有一个更小的常驻药丸。</p>

<p align="center">纯 Java，两个 overlay 窗口，没有 WebView。</p>

<p align="center"><strong>当前版本：</strong> 2.25</p>

<p align="center">
  <img src="docs/assets/og.jpg" alt="小灵岛 — 一个 Android 通知岛" width="100%" />
</p>

<p align="center">
  <strong>下载：</strong>
  <a href="https://github.com/Kreston8/xiaoldao/releases/latest">Android（APK）</a>
  ·
  <a href="https://xiaoldao.kreston8.xyz/zh/">官网</a>
  ·
  <a href="https://github.com/Kreston8/xiaoldao">源码</a>
</p>

[English](README.md) | 中文

## 名字

**小灵岛 (xiaoldao)** —— 一座小小的、亮着的岛。一颗黑色胶囊，需要看的东西才弹出来；桌面上还有一颗更小的药丸。

## 功能

- **消息卡片**：微信或 QQ 通知会显示联系人头像、发送者和一行消息。
- **取件码**：短信里的取件码（`取件码` / `取货码` / `提货码`）显示成 `驿站名：1-2-3456`，双击只复制那串码。
- **外卖**：美团 / 闪购 / 京东 / 七鲜的到达卡片，带实时倒计时，每个平台一个独立开关。
- **待办**：小米笔记（或任何名字里带 笔记 / 便签 / 备忘录 的便签应用）发来的提醒，显示成一张卡片。
- **来电**：来电卡片；Android 12 起系统不再把号码交给第三方应用，所以显示「未知号码」。
- **闹钟**：下一个闹钟提前十五分钟提醒，写着 `还有 N 分钟响铃`。
- **音乐**：一条窄条，专辑封面加当前那句歌词，逐字亮起。
- **常驻药丸**：桌面上更小的一颗，显示天气温度、空气质量 AQI、小灵岛表情、每日一句、农历 · 节气、屏幕时间 · 解锁，每一项都有自己的开关和顺序。
- **手势**：单击打开来源应用；双击复制；左滑永久关掉这条；上滑翻看轮换中的内容；长按后上滑隐藏三分钟。
- **外观**：八种深色调色板加 0–100% 不透明度，两个窗口同时生效。
- **自动更新**：默认关闭；每小时查一次 GitHub Releases，然后把安装包交给系统安装器。

## 截图

浅色主题实拍。每张图里只有一颗岛，位置就是它实际绘制的位置：屏幕顶部居中，紧贴状态栏下沿（`statusBarHeight − 2dp`）。

<p align="center">
  <img src="docs/assets/shot-island.jpg" alt="「岛」页（预览效果）" width="30%" />
  <img src="docs/assets/shot-cards.jpg" alt="取件码卡片" width="30%" />
  <img src="docs/assets/shot-food.jpg" alt="外卖进度卡片" width="30%" />
</p>
<p align="center">
  <img src="docs/assets/shot-music.jpg" alt="音乐歌词条" width="30%" />
  <img src="docs/assets/shot-standby.jpg" alt="桌面常驻小药丸" width="30%" />
  <img src="docs/assets/shot-permissions.jpg" alt="权限页" width="30%" />
</p>

## 安装

1. 打开 [Releases](https://github.com/Kreston8/xiaoldao/releases/latest) 下载最新的 `xiaoldao-*.apk`。
2. 安装。MIUI 会让你允许来自此来源的安装。
3. 打开应用，一行一行授权：悬浮窗权限、通知使用权，需要哪些卡片再开短信权限、电话权限、使用情况访问。
4. MIUI 里再做三件事：应用管理 → 小灵岛 → 权限 → 后台弹出界面 打开；省电策略 → 无限制；自启动 打开。这三样不开，退出应用后小灵岛就回不来了。

只有一个通用安装包，不拆 ABI，没有 native 库。`minSdk 26` 即 Android 8.0 及以上。

## 做不到的事

- **待办卡片**来自便签应用的通知：`com.miui.notes`、`com.miui.notepad` 按包名识别，其他便签应用按名称里是否含 笔记 / 便签 / 备忘录 识别。应用从不直接读取便签数据库。
- **蓝牙电量在 2.16 里被删掉了。** Android 没有公开的配件电量接口（`BATTERY_LEVEL_CHANGED` 需要 `BLUETOOTH_PRIVILEGED`），只有经典蓝牙的耳机又只在自己的私有协议里报电量，与其留一个可能永远没有数字的芯片，不如把功能、界面和那两个蓝牙权限一起删掉。
- **天气**要手填城市，不申请定位权限。点温度会打开小米天气；MIUI 必须允许「后台弹出界面」，否则这次跳转会被静默丢弃。
- **电话**：Android 12 起不再把号码交给第三方应用，卡片显示来电界面暴露的内容，点一下回到通话页。
- **短信**卡片打开的是会话，不是某一条。
- **歌词**来自 `music.163.com`，曲库里没有的歌只显示歌名和歌手。
- **普通通知、验证码和导航**已经不再上岛：`IslandService.allow()` 的白名单只放行上面列出的几类卡片。
- 胶囊不会画到状态栏之上，锁屏时隐藏。
- 卡片**只在桌面显示**（来电和闹钟除外）：别的应用在前台时到达的卡片会等回到桌面，常驻岛在进入任何应用时立刻收起。

## 网络

八个域名，都只在用到时才连：`geocoding-api.open-meteo.com`、`api.open-meteo.com`、`air-quality-api.open-meteo.com`（手填城市，缓存 30 分钟）、`music.163.com`（歌词）、`api.github.com`（release 列表）、`github.com`（备用下载链接），以及 GitHub 跳转后的 `objects.githubusercontent.com` / `release-assets.githubusercontent.com`。没有统计、没有登录、没有别的流量。所有开关都关掉时一次请求都不发。

## 构建

每次改动 `android/**` 的推送都会在 CI 上构建并发版。本地也是一样的 Gradle 工程：

```
cd android
gradle assembleRelease          # 需要 JDK 17 和带 platform 34 的 Android SDK
```

版本号 `2.<批次>.<run 号>`，`versionCode = 1000 + <run 号>`，所以从这个仓库出的包永远能覆盖旧的 `islandcn` 分支出的包。

权限、每一个开关和完整的限制清单在 [android/README.zh.md](android/README.zh.md)（[English](android/README.md)）。

## 项目结构

```text
android/
  app/src/main/java/com/kreston8/islandcn/
    IslandService.java       持有两个 overlay 窗口的前台服务
    IslandView.java          46 dp 胶囊：宽度随内容变化
    StandbyView.java         桌面上更小的常驻药丸
    XiaoldaoView.java        表情：只有两只眼睛
    IslandListener.java      NotificationListenerService —— 白名单入口
    SmsReceiver.java         SMS_RECEIVED，短信取件码不依赖通知
    PhoneWatcher.java        通话状态回调
    AlarmWatcher.java        下一个闹钟，提前十五分钟
    MediaWatcher.java        播放中的媒体会话、封面和进度
    ContentParser.java       分类器：取件码、外卖预计到达
    IslandEvent.java         事件模型与图标/标题规则
    Prefs.java               开关存储
    Look.java                两个窗口的色调与不透明度
    Updater.java             GitHub Release 检查与下载
    MainActivity.java        四个页面：岛 / 常驻 / 权限 / 设置
  app/src/main/res/          字符串、矢量图、启动图标
.github/workflows/           构建 Android APK
docs/                        官网（GitHub Pages）—— 资源与 index.html
```

## 文档

- [android/README.zh.md](android/README.zh.md)：界面怎么排、每一个开关、每一项权限和完整的限制清单。
- [android/README.md](android/README.md)：同一份的英文版。
- [NOTICE](NOTICE)：致谢，以及本项目刻意不主张的东西。

## 许可

MIT，见 [LICENSE](LICENSE)。致谢与商标声明见 [NOTICE](NOTICE)。

---

<p align="center">
  <sub>小灵岛是一个用纯 Java 写的 Android 通知岛。<br/>
  灵感来自 <a href="https://github.com/opencoredev/islandcn">islandcn</a>（MIT）。与 Apple、小米、网易均无关联。</sub>
</p>
