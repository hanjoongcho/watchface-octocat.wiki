[English](Home) | **한국어**

# 옥토캣 워치페이스 위키

**갤럭시 워치 7**을 위한 워치페이스 세 개를 APK 하나에 담았습니다 — **Octocat Dark**, **GitHub Dev**, **GitHub Dev Mono** — 워치의 **꾸미기(Customize)** 의 **Style** 항목에서 골라 씁니다. 셋 다 **Watch Face Format(WFF) v2**로 만들었고 그림은 워치가 직접 그립니다. APK 안에는 XML과 마크 이미지 세 장, 아이콘 아홉 개, 피커 미리보기 한 장, 폰트 하나가 전부이고 실행 코드는 없습니다.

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

- **Octocat Dark** — GitHub 마크를 뒤집어 그린 시계. 순수 `#000000` 450 × 450 화면에 옥토캣 실루엣을 `#0D1117`로 채우고 2.5 px 은색 실선으로 테두리를 두릅니다. 시계는 고양이 머리 안에, 배터리는 두 귀 사이에, 날씨는 목 위에 앉습니다. 9시 방향에는 코파일럿 마크와 읽지 않은 알림 수, 3시 방향을 중심으로 위아래에는 1시에서 내려오는 심박수와 6시에서 올라오는 걸음수가 대칭으로 놓입니다. OLED에서는 마크 바깥의 검정 픽셀이 아예 꺼집니다.
- **GitHub Dev** — 개발자 대시보드. 노트북을 켜고 앉은 코딩 옥토캣과 한 해의 잔디(커밋 그래프) 위에 터미널 느낌의 정보를 얹었습니다 — 날짜, 세이지색 콜론이 들어간 시계, 작은 배터리, 커진 날씨, 걸음수와 심박수, 코틀린 다섯 줄, 읽지 않은 알림 수, `~ $ git commit`. 형광 초록 대신 GitHub 세이지, 순백 대신 `#DCE3EC`로 눌러 AMOLED에서 눈을 찌르지 않고 잘 읽힙니다.
- **GitHub Dev Mono** — 같은 대시보드에서 색을 모두 뺀 스타일. 아트워크 자체를 흑백 사본으로 넣고, 색을 가졌던 두 아이콘도 은색으로 따로 그렸으며, 정보는 다섯 단계 은색 램프(`#DCE3EC`, `#C8D3E0`, `#8A96A6`, `#6E7B8B`, `#55606C`)만 씁니다. 좌표는 GitHub Dev와 상자 하나까지 똑같습니다.

## 실시간으로 보여 주는 것

- **날짜와 시계** — 시각은 워치 설정을 따르고(24시간제, 0 채움), 날짜는 워치 언어로 `12.17 (THU)`처럼 읽힙니다(한국어 로캘의 요일은 워치 기본 폰트로 대체됩니다).
- **날씨** — `[WEATHER.*]`에서 실시간으로 읽습니다: 아이콘, 단위가 붙은 기온, 대시보드에는 날씨 상태와 오늘의 최고/최저(`WEATHER.DAYS.0.*`)까지. 폰이 날씨를 넘겨주지 않으면 조용한 자리표시자(`--` / `No weather`)를 대신 그립니다.
- **배터리** — `PartDraw` + `[BATTERY_PERCENT]` 실시간 벡터 게이지와 옆의 퍼센트 숫자. Octocat Dark와 GitHub Dev는 막대와 숫자가 같은 3단계 색을 씁니다: 51% 이상 초록 `#5EC27E`, 21~50% 노랑 `#E5B85C`, 20% 이하 빨강 `#E57373`. GitHub Dev Mono는 은색 게이지 하나입니다.
- **심박수와 걸음수** — `[HEART_RATE]`와 `[STEP_COUNT]`(천 단위 쉼표 `4,662`). 하트는 두근거리고 발자국은 벽시계 시간 기준으로 흔들립니다.
- **알림** — `[UNREAD_NOTIFICATION_COUNT]`. Octocat Dark에서는 코파일럿 마크 위 말풍선 안에 숫자가 들어가고, 알림이 0보다 클 때만 그립니다.
- **앰비언트(AOD)** — 아트워크가 어두워지고 정보는 빠집니다. 어두운 시계와 날짜만 남아, 상시 표시 OLED에 대시보드가 타지 않습니다.

## 위키 목차

| 페이지 | 내용 |
| --- | --- |
| [스타일 및 세부 사양](스타일-및-세부-사양) | 세 스타일의 손목 위 구성 전부: px 크기·hex 색을 담은 요소 표, 450 × 450 캔버스 좌표, 고리 호 각도, 팔레트, 마크·아이콘 생성 파이프라인, AOD, 0.2.5 ~ 0.2.12 배치 조정 경과 |
| [아키텍처 및 빌드](아키텍처-및-빌드) | WFF v2 XML 구조와 스타일 전환, 포맷 제약, `tools/gen_assets.py`, `tools/check_watchface.py`, 공식 XSD, 로컬 빌드와 GitHub Actions 릴리스 워크플로 |
| [워치 설치 가이드](워치-설치-가이드) | 무선 ADB 페어링과 설치, 워치페이스 추가와 스타일 전환, 폰만 있을 때의 방법, 업데이트, 직접 빌드 |
| [릴리스 히스토리](릴리스-히스토리) | `0.1.0` → `0.2.12` 버전별 날짜·versionCode·커밋·주요 변경과 GitHub Release 자산 |

## 다운로드와 설치

- 최신 APK는 [GitHub Releases](https://github.com/hanjoongcho/watchface-octocat/releases/latest)의 `watchface-octocat-0.2.12.apk`입니다. 첫 정식 릴리스는 [v0.2.5](https://github.com/hanjoongcho/watchface-octocat/releases/tag/v0.2.5)입니다.
- 릴리스는 SemVer `v*` 태그로 배포합니다. 태그를 푸시하면 GitHub Actions가 서명된 릴리스 APK를 빌드해 GitHub Release에 첨부하고, **Actions → Release APK → Run workflow**로 직접 실행할 수도 있습니다.
- 설치에는 워치와 같은 Wi-Fi에 연결된 `adb` PC가 필요합니다: 워치에서 **무선 디버깅**을 켜고 `adb pair`, `adb connect`, `adb install -r watchface-octocat-0.2.12.apk` 순서입니다. 전체 절차는 [워치 설치 가이드](워치-설치-가이드)에 있습니다.
- 설치한 뒤 현재 워치페이스를 길게 누르고 끝까지 스와이프 → **워치페이스 추가** → **Octocat**을 고르고, **꾸미기 → Style**에서 Octocat Dark, GitHub Dev, GitHub Dev Mono 중 하나를 고릅니다.
- 직접 빌드하려면 `./gradlew assembleDebug`를 실행하고 `app/build/outputs/apk/debug/app-debug.apk`를 설치합니다.

## 이 위키의 기준

모든 수치·좌표·색·날짜는 2026-12-19 기준 `hanjoongcho/watchface-octocat` `origin/main`(커밋 `888ec88`, versionName `0.2.12` / versionCode `16`)의 실제 코드와 GitHub 릴리스 데이터를 직접 확인해 작성했습니다. 코드와 위키가 어긋나면 코드가 기준입니다.

- 저장소: <https://github.com/hanjoongcho/watchface-octocat>
- 이슈: <https://github.com/hanjoongcho/watchface-octocat/issues>
- 릴리스: <https://github.com/hanjoongcho/watchface-octocat/releases>
