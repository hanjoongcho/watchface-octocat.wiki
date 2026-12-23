> **This wiki is a viewing mirror.** The source of truth (SSOT) is the documentation committed in the repository: [README.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README.md), [README_ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README_ko.md) and the English/Korean document pairs under [`docs/`](https://github.com/hanjoongcho/watchface-octocat/tree/main/docs). When this page and a repository document disagree, the repository document wins.

**English** | [한국어](Home-ko)

# Octocat Watch Face Wiki

Three watch faces for the **Galaxy Watch 7** in one APK — **Octocat Dark**, **GitHub Dev** and **GitHub Dev Mono** — picked on the watch in **Customize (꾸미기)**. All three are built with the **Watch Face Format (WFF) v2** for **Wear OS 5+**, so the APK holds only XML, three mark images, nine icons, a picker preview and one font — no executable code at all.

| Item | Value |
| --- | --- |
| Latest release | [v0.2.12](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.12) (versionCode 16, 2026-12-19) |
| Package | `me.blog.korn123.watchface.octocat` |
| Requirements | Galaxy Watch 7 or any watch on **Wear OS 5+** (WFF version 2, `minSdk 34`) |
| Format | Watch Face Format (WFF) v2 — declarative XML only, `android:hasCode="false"` |
| Canvas | 450 × 450, circular (`clipShape="CIRCLE"`) |
| License | GPL-3.0 |
| Repository | [hanjoongcho/watchface-octocat](https://github.com/hanjoongcho/watchface-octocat) |

## The three styles

- **Octocat Dark** — the GitHub mark turned inside out on a pure-black OLED field: the clock in the cat's head, the charge between its ears, the weather on its neck, the Copilot mark with the unread notification count at 9 o'clock, and the heart rate and steps symmetric about 3 o'clock. The hairline outline stays softly visible in ambient.
- **GitHub Dev** — a developer dashboard: the coding Octocat on his laptop with the year's contribution graph behind him, overlaid with date, a clock with a sage colon, battery, live weather with today's high and low, steps and heart rate, a Kotlin snippet, the unread notification count and `~ $ git commit`.
- **GitHub Dev Mono** — the same dashboard with every trace of hue removed: monochrome artwork, silver icons and a five-step silver ramp in exactly GitHub Dev's boxes.

## Always-on display

When the wrist is down, the watch drops to its ambient layer: every live reading leaves the face, the artwork dims, and only the clock and the date stay in a dim grey. The three AOD previews are in [docs/preview-aod-dark.png](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/preview-aod-dark.png), [docs/preview-aod-dev.png](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/preview-aod-dev.png) and [docs/preview-aod-dev-mono.png](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/preview-aod-dev-mono.png).

## Download and install (summary)

- The latest APK is `watchface-octocat-0.2.12.apk` on [GitHub Releases](https://github.com/hanjoongcho/watchface-octocat/releases/latest); the first official release is [v0.2.5](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.5).
- Enable **Wireless debugging** on the watch, then on a PC on the same Wi-Fi: `adb pair`, `adb connect`, `adb install -r watchface-octocat-0.2.12.apk`. The full steps are in the [Watch Installation](Watch-Installation) mirror.
- On the watch: long-press the current watch face → swipe to the end → **Add watch face** → **Octocat**, then **Customize → Style** to choose Octocat Dark, GitHub Dev or GitHub Dev Mono.
- Build from source: `./gradlew assembleDebug` and install `app/build/outputs/apk/debug/app-debug.apk`.

## Source documents (SSOT in the repository)

| Repository document | What it covers |
| --- | --- |
| [README.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README.md) · [README_ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README_ko.md) | Overview, previews, download, install summary, credits |
| [docs/styles-and-specs.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.en.md) · [docs/styles-and-specs.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.ko.md) | Element tables, 450 × 450 coordinates, ring arcs, inks, artwork pipeline, AOD, 0.2.5 – 0.2.12 layout tuning |
| [docs/architecture-and-build.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.en.md) · [docs/architecture-and-build.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.ko.md) | WFF v2 XML structure and style switch, tools, local build, GitHub Actions release workflow |
| [docs/watch-installation.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.en.md) · [docs/watch-installation.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.ko.md) | Wireless ADB install, phone-only options, updates, building from source |
| [docs/release-history.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.en.md) · [docs/release-history.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.ko.md) | Version-by-version history, release assets and publishing steps |

## Wiki pages (mirrors)

| Page | Canonical document |
| --- | --- |
| [Styles & Specs](Styles-and-Specs) | [docs/styles-and-specs.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.en.md) |
| [Architecture & Build](Architecture-and-Build) | [docs/architecture-and-build.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.en.md) |
| [Watch Installation](Watch-Installation) | [docs/watch-installation.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.en.md) |
| [Release History](Release-History) | [docs/release-history.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.en.md) |

- Repository: <https://github.com/hanjoongcho/watchface-octocat>
- Issues: <https://github.com/hanjoongcho/watchface-octocat/issues>
- Releases: <https://github.com/hanjoongcho/watchface-octocat/releases>
