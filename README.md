<p align="center">
  <img src="docs/assets/icon.svg" alt="小灵岛" width="120" />
</p>

<h1 align="center">小灵岛</h1>

<p align="center">A notification island for Android — one black pill at the top of the screen, plus a smaller standby pill on the home screen.</p>

<p align="center">Plain Java, two overlay windows, no WebView.</p>

<p align="center"><strong>Current version:</strong> 2.25</p>

<p align="center">
  <img src="docs/assets/og.jpg" alt="小灵岛 — a notification island for Android" width="100%" />
</p>

<p align="center">
  <strong>Download:</strong>
  <a href="https://github.com/Kreston8/xiaoldao/releases/latest">Android (APK)</a>
  ·
  <a href="https://xiaoldao.kreston8.xyz/">Website</a>
  ·
  <a href="https://github.com/Kreston8/xiaoldao">Source</a>
</p>

English | [中文说明](README.zh.md)

## Name

**小灵岛 (xiaoldao)** — a small, bright island. One black capsule that comes out for the things you actually need to see, and a smaller pill that lives on the home screen.

## Features

- **Message cards**: a WeChat or QQ notification shows the contact's avatar, the sender and one line of the message.
- **Pickup codes**: a pickup code in an SMS (`取件码` / `取货码` / `提货码`) is shown as `驿站名：1-2-3456`; a double tap copies just the code.
- **Delivery**: 美团 / 闪购 / 京东 / 七鲜 arrival cards with a live countdown, each platform with its own switch.
- **To-do**: a reminder posted by 小米笔记 (or any notes app whose label says 笔记 / 便签 / 备忘录) shows the item as a card.
- **Calls**: an incoming-call card; on Android 12+ the number is 未知号码 because the platform no longer shares it.
- **Alarm**: a heads-up fifteen minutes before the next clock alarm, with `还有 N 分钟响铃`.
- **Music**: a slim strip with the album art and the current lyric line, lit character by character.
- **Standby pill**: on the launcher, a smaller pill with 天气温度, 空气质量 AQI, 小灵岛表情 (two eyes), 每日一句, 农历 · 节气 and 屏幕时间 · 解锁 — each item with its own switch and its own position.
- **Gestures**: tap opens the source app; double tap copies; swipe left dismisses for good; swipe up cycles what is waiting; long press then swipe up hides the island for three minutes.
- **Appearance**: eight dark tints and a 0–100% opacity slider, applied to both windows at once.
- **Auto update**: off by default; one check per hour against GitHub Releases, then the package is handed to the system installer.

## Screenshots

<p align="center">
  <img src="docs/assets/shot-island.jpg" alt="The 岛 page" width="30%" />
  <img src="docs/assets/shot-cards.jpg" alt="Card styles" width="30%" />
  <img src="docs/assets/shot-permissions.jpg" alt="Permissions" width="30%" />
</p>

## Installation

1. Open [Releases](https://github.com/Kreston8/xiaoldao/releases/latest) and download the newest `xiaoldao-*.apk`.
2. Install it. MIUI will ask you to allow installs from this source.
3. Open the app and grant, one line at a time: 悬浮窗权限, 通知使用权, and — if you want those cards — 短信权限, 电话权限, 使用情况访问.
4. In MIUI: 应用管理 → 小灵岛 → 权限 → 后台弹出界面 on; 省电策略 → 无限制; 自启动 on. Without these three the island cannot be brought back after you leave the app.

There is one universal APK. No ABI split, no native library. `minSdk 26` means Android 8.0 and newer.

## What it cannot do

- **To-do cards** come from the notes app's notification: 小米笔记 (`com.miui.notes`) and `com.miui.notepad` are recognised by package, other notes apps by a label containing 笔记 / 便签 / 备忘录. The app never reads the note database.
- **Bluetooth battery was removed in 2.16.** Android has no public API for accessory battery — `BATTERY_LEVEL_CHANGED` needs `BLUETOOTH_PRIVILEGED` — and classic-only earbuds answer over the vendor's own protocol. Rather than ship a chip that may never show a number, the feature, its UI and both Bluetooth permissions are gone.
- **Weather** is typed by hand: no location permission is requested. The tap opens 小米天气 when it is installed; MIUI must allow 后台弹出界面 for that jump to survive.
- **Calls**: Android 12 and newer gives no phone number to a third-party app. The card shows what the call UI exposes, and tapping it returns to the call screen.
- **SMS** cards open the conversation, not one single message.
- **Lyrics** come from `music.163.com`; a track it does not have shows the title and artist only.
- **Plain notifications, verification codes and navigation** no longer reach the island at all: the whitelist in `IslandService.allow()` only lets through the card kinds listed above.
- The island never draws over the status bar, and it hides on the lock screen.
- Cards are **desktop only** (except calls and alarms): a card that arrives while another app is in front waits for the launcher, and the standby pill hides the moment an app comes forward.

## Network

Eight hosts, all only when the feature is used: `geocoding-api.open-meteo.com`, `api.open-meteo.com`, `air-quality-api.open-meteo.com` (the typed city, cached 30 minutes), `music.163.com` (lyrics), `api.github.com` (the release list), `github.com` (fallback download link), and `objects.githubusercontent.com` / `release-assets.githubusercontent.com` (the redirect GitHub hands back). No analytics, no login, no other traffic. With every switch off the app makes no request at all.

## Build

CI builds on every push that touches `android/**` and publishes a release with the APK. The local route is the same Gradle project:

```
cd android
gradle assembleRelease          # needs JDK 17 and an Android SDK with platform 34
```

Version numbers: `2.<batch>.<run number>`, where `versionCode = 1000 + <run number>` so a build from this repository can always update one from the older `islandcn` fork.

Permissions, every switch and the full list of limits are in [android/README.md](android/README.md) ([中文](android/README.zh.md)).

## Project Structure

```text
android/
  app/src/main/java/com/kreston8/islandcn/
    IslandService.java       Foreground service that owns both overlay windows
    IslandView.java          The 46 dp capsule: width follows the content
    StandbyView.java         The smaller pill on the launcher
    XiaoldaoView.java        The mascot: two eyes and nothing else
    IslandListener.java      NotificationListenerService — the whitelist gate
    SmsReceiver.java         SMS_RECEIVED, so a pickup code arrives without the app
    PhoneWatcher.java        Call-state callback
    AlarmWatcher.java        Next alarm, fifteen minutes ahead
    MediaWatcher.java        Playing media session, cover art and position
    ContentParser.java       Classifier: codes, pickup numbers, delivery ETAs
    IslandEvent.java         Event model and the icon/heading rules
    Prefs.java               Switch store
    Look.java                Tint and opacity for both windows
    Updater.java             GitHub Release checks and download
    MainActivity.java        The four pages: 岛 / 常驻 / 权限 / 设置
  app/src/main/res/          Strings, vectors, launcher icon
.github/workflows/           Build Android APK
docs/                        Website (GitHub Pages) — assets and index.html
```

## Documentation

- [android/README.md](android/README.md): how the screen is laid out, every switch, every permission and the full list of limits.
- [android/README.zh.md](android/README.zh.md): the same in Chinese.
- [NOTICE](NOTICE): credits, and the things this project deliberately does not claim.

## Licence

MIT, see [LICENSE](LICENSE). Credits and trademark notes in [NOTICE](NOTICE).

---

<p align="center">
  <sub>小灵岛 (xiaoldao) is a notification island for Android, written in plain Java.<br/>
  Inspired by <a href="https://github.com/opencoredev/islandcn">islandcn</a> (MIT). Not affiliated with Apple, Xiaomi or NetEase.</sub>
</p>
