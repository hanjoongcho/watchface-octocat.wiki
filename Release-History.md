> **This wiki is a viewing mirror.** The source of truth is [docs/release-history.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.en.md) ([한국어](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.ko.md)). The full version-by-version table, asset hashes and publishing steps live there; when this summary and the repository document disagree, the repository document wins.

**English** | [한국어](릴리스-히스토리)

# Release History (summary mirror)

`hanjoongcho/watchface-octocat` ships as SemVer `v*` tags; `versionName` and `versionCode` live in `app/build.gradle.kts` and rise with every version (`0.1.0` = 1 … `0.2.12` = 16). Two tags and two GitHub Releases exist: **v0.2.5**, the first official release, and **v0.2.12**, the latest. Versions `0.1.0` – `0.2.4` were development milestones recorded as commits.

## Releases

| Version | versionCode | Commit | Highlights |
| --- | --- | --- | --- |
| 0.1.0 | 1 | `f4b7f09` … `0f2c778` | Project started as Octocat Pixel, became Chalkboard, then Octocat Dark; WFF v2 XSD validation in `check_watchface.py` |
| 0.1.1 – 0.1.2 | 2 – 3 | `a2a2442`, `1c660ef` | Centered 1.10× mark, three-row neck; AOD keeps the outline at alpha 90 (~35%) |
| 0.2.0 – 0.2.2 | 4 – 6 | `6868edc`, `ebfe025`, `69e11bd` | Second style GitHub Dev in one APK (`style` list configuration); palette softened to sage and `#DCE3EC` |
| 0.2.3 – 0.2.4 | 7 – 8 | `a0a1502`, `7dc26e8` | Third style GitHub Dev Mono; live vector battery gauge with 3-step colour |
| [v0.2.5](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.5) | 9 | `2cc2780` | **First official release** (2026-12-17 23:11 KST). Symmetric Octocat Dark layout, three-ink battery |
| 0.2.6 – 0.2.9 | 10 – 13 | `df8b9c2`, `75967ab`, `e981332`, `0478d52`, `76ee18a` | Copilot speech bubble, wall-clock motion, wider heart gap, thousands separators, smaller bubble and heart |
| 0.2.10 – 0.2.11 | 14 – 15 | `57bae7f`, `86296bb` | 1.5× footsteps and step count; heart rate 30 px / heart 28 px |
| [v0.2.12](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.12) | 16 | `60f4243` | **Latest release** (2026-12-19 03:57 KST). Heart rate back on the shared r = 200 ring with the heart at r = 200; gathers 0.2.6 – 0.2.12 |

## Release assets

| | v0.2.5 | v0.2.12 |
| --- | --- | --- |
| APK | `watchface-octocat-0.2.5.apk` | `watchface-octocat-0.2.12.apk` |
| Size | 217,956 bytes (212.8 KiB) | 234,112 bytes (228.6 KiB) |
| versionName / versionCode | `0.2.5` / 9 | `0.2.12` / 16 |
| SHA-256 | `e08f87982ce4f3c456e778200605f8f6cf57fdedb179463e1ea6cc41ffa99128` | `43088aa339bae11fb0e87e2830d1783418bb2d07f00cfdb03eaf57fe649ce49d` |
| Commit | `2cc2780` | `60f4243` |
| GitHub Actions run | [50072264984](https://github.com/hanjoongcho/watchface-octocat/actions/runs/50072264984) | [50365868574](https://github.com/hanjoongcho/watchface-octocat/actions/runs/50365868574) |

Both releases verified the APK signature (`apksigner verify`) and confirmed the packaged watch face XML, font, Octocat mark and preview (`aapt2 dump resources`).

After `0.2.12`, PR [#1](https://github.com/hanjoongcho/watchface-octocat/pull/1) polished the Korean README, PR [#2](https://github.com/hanjoongcho/watchface-octocat/pull/2) streamlined both READMEs and linked the wiki, and PR [#3](https://github.com/hanjoongcho/watchface-octocat/pull/3) added the three AOD previews — none changed the version.

## Publishing a release

```bash
git tag v0.2.13
git push origin v0.2.13
```

Pushing an annotated `v*` tag makes the **Release APK** workflow build, verify and attach the signed APK to a new GitHub Release; **Actions → Release APK → Run workflow** with an optional `release_tag` does the same by hand. The release body (Korean and English) is edited on GitHub afterwards. See [Architecture & Build](Architecture-and-Build) for the workflow steps.

Read the full history: **[docs/release-history.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.en.md)**.
