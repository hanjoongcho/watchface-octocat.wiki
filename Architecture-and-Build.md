> **This wiki is a viewing mirror.** The source of truth is [docs/architecture-and-build.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.en.md) ([한국어](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.ko.md)). The full XML walkthrough, tool checks, format constraints and CI steps live there; when this summary and the repository document disagree, the repository document wins.

**English** | [한국어](아키텍처-및-빌드)

# Architecture & Build (summary mirror)

Octocat is not an Android app in the usual sense: it is a **Watch Face Format (WFF) v2** bundle, resource-only, with no Kotlin code, no activity and no service. The system's watch face runtime reads `res/raw/watchface.xml` and draws it; the rest of the APK is artwork, one font and metadata.

## Key facts

| Item | Value |
| --- | --- |
| Format | Watch Face Format (WFF) v2 — Wear OS 5+ |
| Build | AGP 9.0.0, Gradle 9.2.1, JDK 17 (CI) |
| SDK | `compileSdk` 35 / `targetSdk` 35 / `minSdk` 34 |
| Package | `me.blog.korn123.watchface.octocat` |
| Version | `0.2.12` / `versionCode 16` (`app/build.gradle.kts`) |
| Canvas | 450 × 450, `clipShape="CIRCLE"` |
| Packaged assets | `watchface.xml`, `watch_face_info.xml`, 13 drawables (3 marks, 9 icons, 1 picker preview), 1 font |
| Tools | Python 3 with Pillow + numpy (`gen_assets.py`, `check_watchface.py`), optional `xmlschema`/`lxml` for the XSD |
| CI | GitHub Actions — signed release APK on `v*` tags or manual dispatch |
| License | GPL-3.0 |

## How it is put together

- **One APK, three styles** — `UserConfigurations` declares `ListConfiguration id="style"` with `dark`, `dev`, `mono`; the `Scene` uses the same list, and every element of a style sits inside its own option, keeping the three ambient rules separate.
- **Live data** comes only from WFF sources: `[BATTERY_PERCENT]`, `[HEART_RATE]`, `[STEP_COUNT]`, `[UNREAD_NOTIFICATION_COUNT]`, date/time sources and `[WEATHER.*]`. No network, server or account; the manifest is standalone.
- **watchface.xml** — `<Condition>` with `<Expressions>`/`<Compare>`/`<Default>` for the three-step battery, weather availability and the bubble gate; `<Variant mode="AMBIENT" …>` for ambient; `<Transform>` on wall-clock time for motion; `<Template>` for values; `TextCircular` for the two curved figures on Octocat Dark.
- **Manifest and metadata** — `hasCode="false"`, `enableKotlin = false`, WFF format version 2, `<Editable value="true" />` so Customize is reachable, `<MultipleInstancesAllowed value="true" />`.

## Repository layout (documents and sources)

```text
app/src/main/res/raw/watchface.xml        the whole watch face: the style switch + all three styles
app/src/main/res/xml/watch_face_info.xml  picker metadata (preview, editable, multiple instances)
app/src/main/res/values/strings.xml       watch_face_name = Octocat
app/src/main/res/drawable-nodpi/          three 450 × 450 marks, nine icons, the picker preview
app/src/main/res/font/                    mplus_rounded_bold.ttf — M PLUS Rounded 1c Bold, Latin subset
docs/styles-and-specs.en.md / .ko.md      style specs and layout history (SSOT)
docs/architecture-and-build.en.md / .ko.md this document (SSOT)
docs/watch-installation.en.md / .ko.md    installation guide (SSOT)
docs/release-history.en.md / .ko.md       release history (SSOT)
docs/preview*.png                         six 540 × 540 Galaxy Watch 7 mockups (3 faces + 3 AOD)
docs/OFL-MPLUSRounded1c.txt               the font's SIL OFL 1.1 licence
AGENTS.md                                 the repository map for AI agents (guidance, not source)
tools/gen_assets.py                       redraws the marks, the icons, the picker preview and the six mockups
tools/check_watchface.py                  XML, resource refs, data sources, styles, layout, XSD
tools/fetch_wff_schema.sh                 pulls the official WFF v2 XSD into .wff-schema/
art/                                      source artwork for the marks and dashboards
.github/workflows/release-apk.yml         signed release APK build and GitHub Release
```

The 13 drawables in `app/src/main/res/drawable-nodpi/`: `bg_octocat_dark`, `bg_octocat_dev`, `bg_octocat_dev_mono` (450 × 450 marks); `icon_copilot` (56 × 56, read only), `icon_bubble` (68 × 68), `icon_heart` (56 × 56), `icon_heart_mono` (56 × 56), `icon_steps` (136 × 136), `icon_weather_large` (52 × 52), `icon_weather` (48 × 48), `icon_weather_mono` (48 × 48), `icon_bell` (16 × 16), and `preview` (450 × 450 picker preview).

## Tools

- `python3 tools/gen_assets.py` — regenerates 12 drawables and the six `docs/preview*.png` mockups (three interactive faces and three AOD previews) from the layout constants and `art/`. In ambient the dark mark dims to alpha 90 (~35%) and dashboard artwork to alpha 75 (~29%); the mockups frame the face in the Galaxy Watch 7 body on a transparent background.
- `python3 tools/check_watchface.py [--schema path/to/watchface.xsd]` — run before committing. A passing run ends with `OK 13 drawables, 1 fonts, watchface.xml + watch_face_info.xml, 3 styles, WFF v2 XSD`. It checks references, fonts, data sources and templates; the style list; steps formatting; the three daylight README mockups; battery gauge steps; palettes; ambient twins; XML ↔ `gen_assets.py` layout agreement; the r = 222 glass; the bubble gate and wall-clock motion; and optionally the official WFF v2 XSD.
- `tools/fetch_wff_schema.sh` — fetches the official WFF v2 XSD into `.wff-schema/2/` (sparse checkout from `google/watchface`, Apache-2.0, gitignored).

## Format constraints worth remembering

- Zero-padded 24-hour time is `format="hh:mm"` + `hourFormat="24"` (the schema spells it `(h{1,2}):m{1,2}`).
- Battery is a live vector `PartDraw` gauge whose bar width follows `[BATTERY_PERCENT]`; the three-step colour is a `<Condition>` with the darkest `Compare` first. GitHub Dev Mono stays single silver.
- Motion is `<Transform>` on `([SECOND] + [MILLISECOND] / 1000.0)`; no `[ANIMATION_VALUE]` and no `<Animation>` child, and every period divides 60 s.
- Wear OS 5 centres `TextCircular` glyphs on the circle (not the baseline) — the 0.2.11 → 0.2.12 correction.
- Weather is checked through `[WEATHER.IS_AVAILABLE]` with a quiet `<Default>` placeholder.
- Ambient is a second copy: bright elements drop to `alpha="0"` or swap to an `AMBIENT` twin.

## Build and release

```bash
python3 tools/gen_assets.py
tools/fetch_wff_schema.sh
python3 tools/check_watchface.py
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

`.github/workflows/release-apk.yml` (`Release APK`) runs on a `v*` tag push or from **Actions → Release APK → Run workflow**. It builds `./gradlew assembleRelease -PversionName=<version>` with the four signing secrets, renames the APK to `watchface-octocat-<version>.apk`, verifies the signature (`apksigner verify`), checks `raw/watchface`, `font/mplus_rounded_bold`, `drawable/bg_octocat_dark` and `drawable/preview` with `aapt2 dump resources`, uploads the artifact and, when a tag is present, creates the GitHub Release.

Read the full reference: **[docs/architecture-and-build.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.en.md)**.
