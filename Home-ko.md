> **이 위키는 열람용 미러입니다.** 정본(SSOT)은 저장소에 커밋된 문서입니다: [README.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README.md), [README_ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README_ko.md), 그리고 [`docs/`](https://github.com/hanjoongcho/watchface-octocat/tree/main/docs) 아래의 영문·한국어 문서 쌍입니다. 이 페이지와 저장소 문서가 어긋나면 저장소 문서가 기준입니다.

[English](Home) | **한국어**

# 옥토캣 워치페이스 위키

**갤럭시 워치 7**을 위한 워치페이스 세 개를 APK 하나에 담았습니다 — **Octocat Dark**, **GitHub Dev**, **GitHub Dev Mono** — 워치의 **꾸미기(Customize)** 에서 고릅니다. 셋 다 **Wear OS 5 이상**을 위한 **Watch Face Format(WFF) v2**로 만들었고, APK 안에는 XML, 마크 이미지 세 장, 아이콘 아홉 개, 피커 미리보기 한 장, 폰트 하나가 전부이며 실행 코드는 없습니다.

| 항목 | 내용 |
| --- | --- |
| 최신 릴리스 | [v0.2.12](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.12) (versionCode 16, 2026-12-19) |
| 패키지 | `me.blog.korn123.watchface.octocat` |
| 요구 사항 | 갤럭시 워치 7, 또는 **Wear OS 5 이상** 워치 (WFF 버전 2, `minSdk 34`) |
| 형식 | Watch Face Format(WFF) v2 — 선언형 XML만, `android:hasCode="false"` |
| 캔버스 | 450 × 450, 원형 (`clipShape="CIRCLE"`) |
| 라이선스 | GPL-3.0 |
| 저장소 | [hanjoongcho/watchface-octocat](https://github.com/hanjoongcho/watchface-octocat) |

## 세 가지 스타일

- **Octocat Dark** — GitHub 마크를 뒤집어 그린 시계. 순수 검정 OLED 바탕에 시계는 고양이 머리 안에, 잔량은 두 귀 사이에, 날씨는 목 위에 앉습니다. 9시 방향에는 코파일럿 마크와 읽지 않은 알림 수, 3시 방향을 중심으로 위아래에는 심박수와 걸음수가 대칭으로 놓입니다. 윤곽선은 AOD에서도 은은하게 남습니다.
- **GitHub Dev** — 개발자 대시보드. 노트북을 켜고 앉은 코딩 옥토캣과 한 해의 잔디(커밋 그래프) 위에 날짜, 세이지색 콜론이 들어간 시계, 배터리, 오늘의 최고·최저까지 보여 주는 실시간 날씨, 걸음수와 심박수, 코틀린 코드 한 토막, 읽지 않은 알림 수, `~ $ git commit`을 얹었습니다.
- **GitHub Dev Mono** — 같은 대시보드에서 색을 모두 뺀 스타일. 아트워크는 흑백 사본, 아이콘은 은색, 정보는 다섯 단계 은색 램프만 쓰며 좌표는 GitHub Dev와 상자 하나까지 똑같습니다.

## AOD(상시 표시)

손목을 내리면 워치는 상시 표시층으로 전환됩니다. 실시간 정보는 사라지고, 아트워크는 어두워지며, 시계와 날짜만 흐린 회색으로 남습니다. AOD 미리보기 세 장은 [docs/preview-aod-dark.png](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/preview-aod-dark.png), [docs/preview-aod-dev.png](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/preview-aod-dev.png), [docs/preview-aod-dev-mono.png](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/preview-aod-dev-mono.png)에 있습니다.

## 다운로드와 설치 (요약)

- 최신 APK는 [GitHub Releases](https://github.com/hanjoongcho/watchface-octocat/releases/latest)의 `watchface-octocat-0.2.12.apk`입니다. 첫 정식 릴리스는 [v0.2.5](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.5)입니다.
- 워치에서 **무선 디버깅**을 켜고, 같은 Wi-Fi의 PC에서 `adb pair`, `adb connect`, `adb install -r watchface-octocat-0.2.12.apk` 순서로 설치합니다. 전체 절차는 [워치 설치 가이드](워치-설치-가이드) 미러에 있습니다.
- 워치에서 현재 워치페이스를 길게 누르고 끝까지 스와이프 → **워치페이스 추가** → **Octocat**을 고른 뒤, **꾸미기 → Style**에서 Octocat Dark, GitHub Dev, GitHub Dev Mono 중 하나를 고릅니다.
- 직접 빌드하려면 `./gradlew assembleDebug`를 실행하고 `app/build/outputs/apk/debug/app-debug.apk`를 설치합니다.

## 저장소 정본 문서 (SSOT)

| 저장소 문서 | 내용 |
| --- | --- |
| [README.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README.md) · [README_ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/README_ko.md) | 소개, 미리보기, 다운로드, 설치 요약, 크레딧 |
| [docs/styles-and-specs.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.en.md) · [docs/styles-and-specs.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.ko.md) | 요소 표, 450 × 450 좌표, 고리 호 각도, 색, 아트워크 파이프라인, AOD, 0.2.5 – 0.2.12 배치 조정 경과 |
| [docs/architecture-and-build.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.en.md) · [docs/architecture-and-build.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.ko.md) | WFF v2 XML 구조와 스타일 전환, 도구, 로컬 빌드, GitHub Actions 릴리스 워크플로 |
| [docs/watch-installation.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.en.md) · [docs/watch-installation.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.ko.md) | 무선 ADB 설치, 폰만 있을 때의 방법, 업데이트, 직접 빌드 |
| [docs/release-history.en.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.en.md) · [docs/release-history.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.ko.md) | 버전별 히스토리, 릴리스 자산, 릴리스 발행 절차 |

## 위키 페이지 (미러)

| 페이지 | 정본 문서 |
| --- | --- |
| [스타일 및 세부 사양](스타일-및-세부-사양) | [docs/styles-and-specs.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/styles-and-specs.ko.md) |
| [아키텍처 및 빌드](아키텍처-및-빌드) | [docs/architecture-and-build.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/architecture-and-build.ko.md) |
| [워치 설치 가이드](워치-설치-가이드) | [docs/watch-installation.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.ko.md) |
| [릴리스 히스토리](릴리스-히스토리) | [docs/release-history.ko.md](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/release-history.ko.md) |

- 저장소: <https://github.com/hanjoongcho/watchface-octocat>
- 이슈: <https://github.com/hanjoongcho/watchface-octocat/issues>
- 릴리스: <https://github.com/hanjoongcho/watchface-octocat/releases>
