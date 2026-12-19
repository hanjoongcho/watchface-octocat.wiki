**English** | [한국어](Home-ko)

# Octocat Watch Face Wiki

Three watch faces for the **Galaxy Watch 7** in one APK — **Octocat Dark**, **GitHub Dev**, and **GitHub Dev Mono** — and a **Style** row in **Customize (꾸미기)** to switch between them. All three are built with the **Watch Face Format (WFF) v2**, so the watch itself draws them: the APK holds XML, three mark images, nine icons, a picker preview and one font — no executable code at all.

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

- **Octocat Dark** — the GitHub mark turned inside out: a 450 × 450 field of pure `#000000`, the Octocat silhouette filled with `#0D1117` and traced with a 2.5 px silver hairline. The clock sits in the cat's head, the battery between its ears, the weather on its neck; the Copilot mark with the unread notification count is at 9 o'clock, and the heart rate (from 1 o'clock) and the steps (from 6 o'clock) are symmetric about 3 o'clock. On an OLED the black field switches off completely.
- **GitHub Dev** — a developer dashboard: the coding Octocat on his laptop with the year's contribution graph behind him, and over it a terminal-flavoured read-out — date, a clock with a sage colon, a battery token, a large weather block, steps and heart rate, five lines of Kotlin, the unread notification count and `~ $ git commit`. Muted to GitHub sage and `#DCE3EC` so an AMOLED reads instead of glaring.
- **GitHub Dev Mono** — the same dashboard with every trace of hue taken out: the artwork ships as a monochrome copy, the two icons that carried colour have their own silver drawings, and the read-out keeps only a five-step silver ramp (`#DCE3EC`, `#C8D3E0`, `#8A96A6`, `#6E7B8B`, `#55606C`). Every box is GitHub Dev's own.

## What it shows live

- **Date and clock** — the time follows the watch (24-hour, zero-padded) and the date reads `12.17 (THU)` in the watch's own language (a Korean locale falls back to the watch's font for the weekday).
- **Weather** — live from `[WEATHER.*]`: an icon, the temperature with its unit, and on the dashboards the condition name and today's high / low (`WEATHER.DAYS.0.*`). When the phone has no weather to give, a quiet placeholder (`--` / `No weather`) is drawn instead.
- **Battery** — a live vector gauge (`PartDraw` + `[BATTERY_PERCENT]`) with the percentage beside it. On Octocat Dark and GitHub Dev the bar and the figure read in three inks: green `#5EC27E` above 50 %, amber `#E5B85C` from 21 to 50 %, soft red `#E57373` at 20 % or less. GitHub Dev Mono keeps its single silver gauge.
- **Heart rate and steps** — `[HEART_RATE]` and `[STEP_COUNT]` (with thousands separators, `4,662`), with pulsing hearts and rocking footsteps on wall-clock time.
- **Notifications** — `[UNREAD_NOTIFICATION_COUNT]`; on Octocat Dark the count sits in a speech bubble over the Copilot mark, drawn only while it is above zero.
- **Ambient (AOD)** — the artwork dims and the read-out leaves; only a dim clock and date stay, so an always-on OLED does not burn the dashboard into itself.

## Wiki contents

| Page | What it covers |
| --- | --- |
| [Styles & Specs](Styles-and-Specs) | Everything on the wrist in all three styles: element tables with px sizes and hex inks, 450 × 450 canvas coordinates, ring arcs, palettes, the mark and icon pipeline, AOD, and how 0.2.5 – 0.2.12 tuned the layout |
| [Architecture & Build](Architecture-and-Build) | WFF v2 XML structure and the style switch, format constraints, `tools/gen_assets.py`, `tools/check_watchface.py`, the official XSD, local builds and the GitHub Actions release workflow |
| [Watch Installation](Watch-Installation) | Wireless ADB pairing and install on the watch, adding the face and switching styles, phone-only options, updating and building from source |
| [Release History](Release-History) | `0.1.0` → `0.2.12` version by version: date, versionCode, commit and highlights, plus the GitHub Release assets |

## Download and install

- The latest APK is `watchface-octocat-0.2.12.apk` on [GitHub Releases](https://github.com/hanjoongcho/watchface-octocat/releases/latest). The first official release is [v0.2.5](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.5).
- Releases ship as SemVer `v*` tags; pushing a tag makes GitHub Actions build a signed release APK and attach it to the GitHub Release. A release can also be dispatched by hand from **Actions → Release APK → Run workflow**.
- Installing needs a PC with `adb` on the same Wi-Fi as the watch: enable **Wireless debugging** on the watch, `adb pair`, `adb connect`, then `adb install -r watchface-octocat-0.2.12.apk`. Full steps are in [Watch Installation](Watch-Installation).
- After installing, long-press the current watch face → swipe to the end → **Add watch face** → **Octocat**, then **Customize → Style** to choose Octocat Dark, GitHub Dev or GitHub Dev Mono.
- To build yourself: `./gradlew assembleDebug` and install `app/build/outputs/apk/debug/app-debug.apk`.

## Basis of this wiki

Every number, coordinate, colour and date here was checked against the actual code of `hanjoongcho/watchface-octocat` `origin/main` (commit `888ec88`, versionName `0.2.12` / versionCode `16`) and the GitHub release data as of 2026-12-19. Where code and wiki disagree, the code wins.

- Repository: <https://github.com/hanjoongcho/watchface-octocat>
- Issues: <https://github.com/hanjoongcho/watchface-octocat/issues>
- Releases: <https://github.com/hanjoongcho/watchface-octocat/releases>
