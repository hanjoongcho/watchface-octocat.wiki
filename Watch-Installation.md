> **This wiki is a viewing mirror.** The source of truth is [docs/watch-installation.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.en.md) ([한국어](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.ko.md)). When this summary and the repository document disagree, the repository document wins.

**English** | [한국어](워치-설치-가이드)

# Watch Installation (summary mirror)

Getting Octocat onto a Galaxy Watch 7 (or any Wear OS 5+ watch): wireless ADB, adding the face, picking a style, phone-only routes and building from source.

## Requirements

- A **Galaxy Watch 7**, or any watch on **Wear OS 5+** — WFF v2, `minSdk 34`.
- For wireless ADB: a PC with `adb` on the **same Wi-Fi** as the watch (or a phone with an ADB tool).
- The APK: `watchface-octocat-0.2.12.apk` from [GitHub Releases](https://github.com/hanjoongcho/watchface-octocat/releases/latest) ([v0.2.12](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.12)).

## Wireless ADB (step by step)

1. **On the watch:** `Settings → About watch → Software information`, tap **Software version** five times; `Settings → Developer options → Wireless debugging` → on; tap **Pair new device** and keep that screen open (it shows the **pairing IP:port** and a 6-digit code; the main screen shows a separate **connect IP:port**).
2. **On the PC:**

   ```bash
   adb pair 192.168.0.42:37251      # pairing IP:port, then the 6-digit code
   adb connect 192.168.0.42:40001   # connect IP:port from the main wireless-debugging screen
   adb install -r watchface-octocat-0.2.12.apk
   ```

   Pairing and connect ports are different; the pairing code is only valid while its screen stays open; the connect port changes whenever wireless debugging is toggled.
3. **On the watch, apply it:** long-press the current watch face → swipe to the end → **Add watch face** → **Octocat**, then **Customize → Style** → **Octocat Dark**, **GitHub Dev** or **GitHub Dev Mono** → **OK**.

The face declares `<Editable value="true" />` in `watch_face_info.xml`; without it the three styles would ship but nothing would offer them. The same Style row appears in **Galaxy Wearable → Watch faces → Customize**.

## Phone-only install

Installing the APK on the phone does **not** install it on the watch. Options used with this face:

- **Bugjaeger** — send the APK from the **Packages** tab; the free tier plays ads at media volume, so keep the media volume at 0 while using it.
- **aShell You** (`DP-Hridayan/aShellYou`, GPL-3.0, F-Droid) — ad-free open-source ADB shell.
- **WatchPush** (`GPTmadeit/WatchPush`) — small Wear OS APK push utility.
- **Termux** — `pkg install android-tools` and run the same `adb` commands (get it from F-Droid `com.termux` or `termux/termux-app` releases).

On a **phone hotspot**, aShell You may refuse with “Wi-Fi is off”; use Termux for ADB or Bugjaeger with media volume at 0. Once on the watch, apply it from the watch's list: long-press the face → **+** → **Downloaded** (or **Galaxy Wearable → Watch faces → Downloaded**).

## Update, remove, build

- **Update:** `adb install -r watchface-octocat-<version>.apk` (`versionCode` rises every version; 16 for `0.2.12`).
- **Remove:** `adb uninstall me.blog.korn123.watchface.octocat`.
- **Build from source:**

  ```bash
  ./gradlew assembleDebug
  adb install -r app/build/outputs/apk/debug/app-debug.apk
  ```

  Signed releases come from the **Release APK** workflow on a `v*` tag or **Actions → Release APK → Run workflow**; see [Architecture & Build](Architecture-and-Build) for the workflow.

Read the full guide: **[docs/watch-installation.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.en.md)**.
