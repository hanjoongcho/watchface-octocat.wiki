> **This wiki is a viewing mirror.** The source of truth is [docs/styles-and-specs.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.en.md) ([한국어](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.ko.md)). The full element tables, every box coordinate, ink and layout-tuning detail live there; when this summary and the repository document disagree, the repository document wins.

**English** | [한국어](스타일-및-세부-사양)

# Styles & Specs (summary mirror)

Three watch faces in one WFF v2 bundle on a 450 × 450 circular canvas. All numbers below are checked against `app/src/main/res/raw/watchface.xml`, `tools/gen_assets.py` and `tools/check_watchface.py` at `0.2.12` (versionCode 16).

## The three styles

| Style | What it is |
| --- | --- |
| **Octocat Dark** | The GitHub mark turned inside out: pure `#000000` field, `#0D1117` silhouette with a 2.5 px `#D2DCE6` hairline. Clock in the head, battery between the ears, weather on the neck, Copilot mark and unread count at 9 o'clock, heart rate from 1 o'clock and steps from 6 o'clock symmetric about 3 o'clock. |
| **GitHub Dev** | Developer dashboard over the coding-Octocat artwork: date, three-part clock with a `#4EA86E` colon, small battery token, live weather with condition and high/low, steps and heart rate, five lines of Kotlin, notification count (`Alerts`), `~ $ git commit`. Palette muted to GitHub sage and `#DCE3EC`. |
| **GitHub Dev Mono** | GitHub Dev box for box, in a five-step silver ramp (`#DCE3EC`, `#C8D3E0`, `#8A96A6`, `#6E7B8B`, `#55606C`), with monochrome artwork and silver drawings of the two colour icons. Never grows a hue. |

## What is on the wrist

- **Octocat Dark** — date `12.17 (THU)` 25 px `#9EAAB9`; clock `12:34` 94 px `#FFFFFF`; 52 px weather icon + temperature 26 px; battery gauge 34 × 20 with the percentage 26 px in three inks (`#5EC27E` > 50%, `#E5B85C` 21–50%, `#E57373` ≤ 20%); Copilot 34 px with a 34 × 34 speech bubble and 14 px count shown only while `[UNREAD_NOTIFICATION_COUNT] > 0`; heart 28 px at 61° and heart rate 30 px on `TextCircular` r = 200, 68–86°; footsteps 68 px at 145° / r = 185 and steps 36 px on r = 200, 133–95° with thousands separators. Hearts pulse 1.0 ↔ 1.15, footsteps rock ±10°, both every second.
- **GitHub Dev** — date 24 px with a sage rule; clock 54 px in hour/colon/minute boxes; battery token 30 × 18 with 20 px percentage and 10 px `BATTERY`; weather icon 48 px, temperature 38 px, condition 17 px, high/low 14 px; steps 21 px and heart rate 21 px beside 28 px / 20 px icons; five 11 px Kotlin lines; notifications pill (`Alerts`); terminal pill `~ $ git commit` with a block cursor and a sage bar.
- **GitHub Dev Mono** — the same boxes as GitHub Dev; the heart, weather icon and artwork are silver or monochrome (`bg_octocat_dev_mono`), and every ink comes from the silver ramp only.

## Canvas and inks

- Every style lives in a 450 × 450 coordinate space; the device crops it to a circle of radius 222 around (225, 225), and every box and shape stays inside that glass.
- Representative Octocat Dark boxes: mark `0 / 0 / 450 / 450`; date `75 / 122 / 300 / 36`; clock `75 / 148 / 300 / 134`; weather icon `199 / 302 / 52 / 52`; temperature `125 / 356 / 200 / 40`; battery gauge `PartDraw` cell `175 / 29 / 34 / 20`; battery `218 / 20 / 80 / 38`; Copilot `21 / 217 / 34 / 34`; bubble `21 / 185 / 34 / 34`; heart `386 / 114 / 28 / 28`; steps icon `297 / 343 / 68 / 68`.
- GitHub Dev draws only from its own palette: `#DCE3EC` figures and words, `#C8D3E0` cell and plain code lines, `#8A96A6` labels and date, `#6E7B8B` quiet lines, `#4EA86E` colon/rule/bottom bar, `#5EC27E` terminal and cursor, `#3F8E5D` terminal hairline, `#7AA2F7` / `#B084EB` syntax inks, and the battery's three steps.

## Layout tuning: 0.2.5 → 0.2.12

- **0.2.5** — charge moved between the ears, heart rate and steps made symmetric about 3 o'clock, Copilot mark and unread count at 9 o'clock.
- **0.2.6** — Copilot speech bubble gated by `[UNREAD_NOTIFICATION_COUNT] > 0`; larger rocking footsteps and pulsing hearts.
- **0.2.7** — bubble settled onto the mark; every motion switched to wall-clock time `([SECOND] + [MILLISECOND] / 1000.0)` with periods dividing 60 s.
- **0.2.8 – 0.2.10** — wider heart gap, growing footsteps (42 → 46 → 68 px at r = 185 / 145°), larger step count (36 px, arc 133–95°), thousands separators on Octocat Dark, smaller bubble and heart, battery gauge 34 × 20 with 26 px percentage.
- **0.2.11 – 0.2.12** — heart rate 30 px and heart 28 px; after the Watch 7 showed `TextCircular` centres glyphs on the circle, both sit on the shared r = 200 ring (heart box `386 / 114`, arc 68–86°).

## Ambient (AOD)

| Style | Artwork in ambient | What stays | Inks |
| --- | --- | --- | --- |
| Octocat Dark | mark alpha 90 (~35%) | clock, date | clock `#7E8B99`, date `#55606C` |
| GitHub Dev | artwork alpha 75 (~29%) | date, three-part clock | both `#6E7B8B`, colon `#3F8E5D` |
| GitHub Dev Mono | artwork alpha 75 (~29%) | date, three-part clock | date `#6E7B8B`, clock `#8A96A6`, colon `#55606C` |

Everything else — weather, icons, figures, the Copilot mark, the bubble, all motion — drops to `alpha="0"` in ambient.

## Where the numbers live

- `app/src/main/res/raw/watchface.xml` — the face itself.
- `tools/gen_assets.py` — layout constants and generators for the marks, icons and six `docs/preview*.png` mockups.
- `tools/check_watchface.py` — compares the XML, layout constants and previews, and checks the r = 222 glass, battery steps, bubble gate, motion and ambient twins.

Read the full reference: **[docs/styles-and-specs.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.en.md)**.
