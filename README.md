# 🛠️ Field Tool

<p align="center">
  <a href="https://github.com/idria1437/Field_tool/releases/latest">
    <img alt="최신 APK 내려받기" src="https://img.shields.io/badge/APK_v3.52-내려받기-2ea44f?style=for-the-badge&logo=android&logoColor=white">
  </a>
  <img alt="Android 10 이상" src="https://img.shields.io/badge/Android-10_이상-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="버전" src="https://img.shields.io/badge/version-v3.52-4fe3e8?style=for-the-badge">
</p>

**LTE·5G 기지국 신호와 Wi-Fi·유선랜 정보를 1초마다 보여 주는 현장용 앱**입니다.
셀 정보 확인, 주소 찾기, 나침반·기울기, 점검요청 양식 작성, 무선국 방문 관리까지 한 앱에서 끝냅니다.

| | 탭 | 하는 일 |
|---|---|---|
| 1 | **LTE/5G** | RSRP·SINR·RSRQ·PCI, Band·PCI·PLMN·TAC, CA·SA/NSA, 속도 측정, 현장 버튼 |
| 2 | **WIFI/LAN** | Wi-Fi·유선랜 주소(IP·서브넷·게이트웨이·DNS), 핑 테스트 6회 |
| 3 | **주소검색** | 구글 시트 주소 목록 검색, 네이버지도 바로열기, 줄 추가·수정 |
| 4 | **나침반/최적화** | 지도 위 나침반, 기준선 1·2·3, 기울기(`0° 기준`·`초기화`), 센서 정확도 |
| 5 | **불만콜** | [5G 공동망 점검요청] 양식, Debug Screen 캡쳐본 OCR 자동 입력, 현장 워터마크 카메라 |
| 6 | **무선국** | 주소 여러 줄을 지도 번호 핀으로 찍기, `진행 / 합격 / 불합격` 토글, 가까운 순·번호 순 추천, 불합격 메모, 현황 메일 보내기 |

탭 순서는 `편집`의 `탭 순서`에서 바꿀 수 있고, **`1화면 대시보드`** 를 고르면 여섯 탭 대신 위젯을 한 화면에 모아 봅니다.
기본은 어두운 테마이고 `밝게`로 바꾼 선택은 앱을 다시 열어도 남습니다. **v3.40**부터 앱에서 `밝게/어둡게`를 바꾸면 바탕화면의 **신호 위젯 · 주소 바로열기 위젯**과 **바로열기 팝업**도 함께 같은 테마로 바뀝니다.
**v3.41**부터는 폴드 펼침·태블릿 가로(화면 가로폭 **600dp 이상**)에서 여섯 탭 중 **원하는 두 탭을 좌·우 2분할 화면**으로 나란히 띄웁니다. `설정` 바 끝의 **`태블릿: 자동 / ON / OFF`** 버튼으로 화면 폭과 관계없이 켜거나 끌 수 있습니다.
**v3.42**부터는 메신저에서 공유한 **NTOSS `applink` 링크**를 **네이버지도 위치 마커**(`nmap://place`)로 열고(시설 이름이 없으면 `지정 위치`), 구글 시트 **조회(`doGet`)에도 저장해 둔 PIN을 함께 보냅니다**.
**v3.43**부터는 여섯 번째 **`무선국`** 탭이 생겼습니다 — 주소 여러 줄을 붙여넣어 지도 핀으로 찍고(`국소명 / 주소`·탭 구분 인식), 핀을 탭해 `합격`을 표시합니다. **v3.44**에서 `주소 목록 / 편집`(중간 끼워 넣기·삭제·번호 다시 매기기) · `순서 고정 ON/OFF` · 지도 기본 15단계 확대 · 길게 눌러 빨간 불합격 메모가 붙었고, **v3.47**에서 `진행 / 합격 / 불합격` 토글과 지도 손가락 드래그가 더해졌습니다. 같은 기간 LTE CA의 `BW`가 보조 셀 값(`20 MHz`)으로 잘못 나오거나 `-`로 비던 문제를 주 셀 기준으로 고쳤고(v3.43·v3.47), **v3.46**부터 현장 테스트 버튼 가운데 `통화종료` 자리가 **`히든메뉴`**(`319712358*`)입니다. **v3.48**부터 `주소검색`·`무선국`·주소 위젯의 `NTOSS 지도` 바로가기 버튼을 걷어 내고 `지도 ↗` 하나만 남겼고, 나침반 `기준 1·2·3` 선을 노란 기본선과 같은 굵기(`2.5dp`)·갈매기 화살표로 통일했습니다. **v3.49·v3.50**에서는 LTE `BW` 안내를 `N/A = 미지원 (RI는 공개 API 없음 · BW는 기기 보고값 기준)`으로 보강하고 값이 들어온 출처만 `BW 참고:` 줄을 덧붙이며, `무선국` 목록 각 줄에 파란 `위치`(지도 중심 이동)·`지도 ↗`를 나란히 올리고 카드 제목을 `다음 추천`·`✓ 합격`·`📌 불합격 / 메모`로 줄였습니다. **v3.51**에서는 `무선국` 탭에 **`메일 보내기`** 버튼이 생겨 점검 현황(메모 포함)을 폰 메일 앱으로 바로 보낼 수 있습니다. **v3.52**에서는 `BW 참고:` 줄의 약자(`ID`·`CH`·`SS`)를 원래 이름 **`CellIdentity`·`PhysicalChannel`·`ServiceState`**로 바꾸고, kHz 원본값을 **MHz**로 옮겨 적습니다(`10000`→`10`, `100000`→`100`, `1400`→`1.4` MHz · 예: `BW 참고: CellIdentity=10 MHz · ServiceState=[20, 10, 100] MHz`, 미지원 `UNAVAILABLE` 값은 `-`).

## 📥 바로 내려받기

[**최신 릴리스 내려받기 →**](https://github.com/idria1437/Field_tool/releases/latest)

1. 위 링크에서 `FieldTool_3.52.apk`를 폰으로 내려받습니다.
2. 파일을 열어 설치합니다. 처음 한 번은 **"출처를 알 수 없는 앱 허용"** 을 물어볼 수 있습니다.
3. 앱을 열고 **권한 허용**을 누르면 바로 측정이 시작됩니다.

> 서명이 같은 디버그 빌드라서, 새 버전은 이전 앱을 지우지 않고 **덮어 설치**하면 됩니다.

## 목차

1. [상단 바 · 1화면 대시보드 · 테마](#1-상단-바--1화면-대시보드--테마)
2. [2분할 화면 — 폴드 펼침 · 태블릿](#2-2분할-화면--폴드-펼침--태블릿)
3. [LTE / 5G — 실시간 셀 정보 · 속도 측정 · 플로팅 창](#3-lte--5g--실시간-셀-정보--속도-측정--플로팅-창)
4. [WIFI / LAN — Wi-Fi · 유선랜 · 핑](#4-wifi--lan--wi-fi--유선랜--핑)
5. [주소검색 — 지도 바로열기 · 구글 시트](#5-주소검색--지도-바로열기--구글-시트)
6. [구글 시트 연동 방법 — 읽기 전용 · Apps Script 웹 앱](#6-구글-시트-연동-방법--읽기-전용--apps-script-웹-앱)
7. [나침반 / 최적화 — 지도 나침반 · 기준선 · 기울기](#7-나침반--최적화--지도-나침반--기준선--기울기)
8. [불만콜 — 점검요청 양식 · 워터마크 사진 · OCR](#8-불만콜--점검요청-양식--워터마크-사진--ocr)
9. [무선국 — 주소 핀 지도 · 방문 관리](#9-무선국--주소-핀-지도--방문-관리)
10. [설치와 첫 실행](#10-설치와-첫-실행)
11. [권한 안내](#11-권한-안내)
12. [기기·통신사별로 다른 부분](#12-기기통신사별로-다른-부분)
13. [개인정보](#13-개인정보)
14. [개발자용](#14-개발자용)

---

## 1. 상단 바 · 1화면 대시보드 · 테마

![상단 바와 1화면 대시보드, 편집 화면, 밝은 테마](docs/guide_1_dashboard.png)

*그림 1/8 — 상단 `설정` 바 · 1화면 대시보드 · 편집 배너 · 밝은 테마(아래 왼쪽)와 `5탭 모드` 편집 배너(아래 오른쪽 · 지금은 `6탭 모드`)*

- **① 상단 바** — 왼쪽에 `Field Tool` 제목, 오른쪽에 `● 실시간 감시 중 16:51:26`(1초마다 셀 값을 읽고 있다는 표시)만 남았습니다(**v3.33**).
  - **`설정` 바** — **v3.35**부터 `Field Tool` 머리글 **바로 아래**에 있고, 탭 바는 `현재 위치`·`날씨` 줄 아래로 내려갔습니다. 탭 바처럼 둥근 알약 없이 `설정` 이름표와 세로 구분선(`|`)으로 나뉜 **글자 버튼** 여섯 개(`밝게/어둡게`·`✎ 편집`·`도움말 ↗`·`의견 보내기`·`플로팅`·`LTE/5G 전환 ↗`)가 한 줄로 놓입니다. **v3.41**부터 이 바를 **가로로 스크롤**할 수 있고, 맨 오른쪽 구분선 뒤에 **`태블릿: 자동`** 버튼이 붙어 일곱 개가 됩니다(누를 때마다 `자동 → ON → OFF → 자동`). 좁은 폰(360~393dp)에서는 기존 여섯 버튼이 그대로 보이고 `태블릿` 버튼이 오른쪽에 살짝 걸쳐 있어 옆으로 밀면 나오며, 폴드 펼침·태블릿 가로에서는 일곱 버튼이 한눈에 들어옵니다(**v3.41**). 켜짐 상태가 있는 `편집`(편집 중 `✓ 완료`)과 `플로팅`(창이 떠 있을 때)만 탭 선택처럼 옅은 바탕·테두리로 강조됩니다(**v3.35**). 큰 글씨에서도 글씨가 칸에 맞춰 조금 작아질 뿐 잘리지 않습니다. `의견 보내기`를 누르면 구분·내용·사진을 보내는 창이 열립니다.
- **② 1화면 대시보드** — `현재 위치`(지번 주소)·`날씨`·`지도·나침반`·`LTE`·`5G NR`·`속도 측정`·현장 버튼 카드를 한 화면에 모읍니다(v3.38에서 `각도계 · 기울기`·`사진 높이 측정` 카드는 없앴습니다). 날씨 카드의 **`한파주의보`·`대설경보` 배지**는 지금 주소(시·군)에 특보가 발효 중일 때만 붙고, `강수예측 ↗`로 기상청 레이더를 엽니다.
- **③ 배터리 카드 · 충전 상태 바 · `갤러리 ↗` · `화면 캡쳐`** — 대시보드에서는 `● 배터리 81% · 충전 중 (AC) · 38°C` 카드로, 다른 탭에서는 화면 맨 아래 띠(`충전 중 (AC)`·전압·전류·전력·`81% 38°C`)로 보입니다. 그 띠 오른쪽 끝에 기기 발열 단계 배지 **`발열: 정상`**(v3.39 — 정상 초록 · 약함 노랑 · 보통 주황 · 심각 빨강, 기기가 단계를 주지 않으면 `발열: 확인 불가` 회색)가 붙습니다. 맨 아래 `갤러리 ↗`와 `화면 캡쳐`(지금 화면을 갤러리에 바로 저장)가 늘 있습니다.
- **④ 편집 배너 — `1화면 대시보드` · 탭 순서 · 글씨 크기** — `편집`을 누르면 머리글 아래에 `편집 중` 줄이 열리고 `6탭 모드` ↔ `1화면 대시보드`(지금 구성 강조 · v3.43부터 여섯 탭이라 이름이 `6탭 모드`입니다), `탭 순서`(`◀`·`▶`·`기본 순서`), `글씨 크기`(`0.9x`·`1.0x`·`1.15x`)를 고릅니다. 위젯마다 `▲ ▼`·크기(`반칸`·`작게`·`기본`)·`삭제`, `+ 위젯 추가`, `기본 배치로 되돌리기`가 있습니다.

## 2. 2분할 화면 — 폴드 펼침 · 태블릿

![폴드 펼침·태블릿의 좌·우 2분할 화면과 태블릿: 자동 / ON / OFF](docs/guide_7_tablet_split.png)

*그림 2/8 — 800dp 태블릿의 좌·우 2분할(왼쪽 `LTE/5G` | 오른쪽 `주소검색`, 오른쪽은 `나침반/최적화`), 폴드7 펼침 680dp, `태블릿: OFF` 1화면, 393dp 폰의 `태블릿: ON`과 `설정` 바 확대*

- **① 좌·우 2분할 (v3.41)** — 화면 가로폭이 **600dp 이상**(폴드7 펼침 약 680~800dp, 태블릿 가로 약 800~1200dp)이면 `LTE/5G`·`WIFI/LAN`·`주소검색`·`나침반/최적화`·`불만콜`·`무선국` 중 **원하는 두 탭을 좌·우에 나란히** 보여 줍니다. 기본은 왼쪽 `LTE/5G`, 오른쪽 `주소검색`이고, 좌·우 패널은 같은 폭에 가운데 1dp 세로 구분선으로 나뉘며 각자 스크롤합니다.
- **② 패널별 컴팩트 탭 바** — 패널마다 위에 컴팩트 탭 바(`LTE`·`WIFI`·`주소`·`나침반`·`불만콜`·`무선국`)가 따로 있어 왼쪽 `LTE/5G`·오른쪽 `나침반/최적화`처럼 서로 다른 탭을 둘 수도, 같은 탭을 양쪽에 둘 수도 있습니다. 마지막으로 고른 왼쪽/오른쪽 탭은 저장되어 앱을 다시 열어도 그대로입니다.
- **③ `태블릿: 자동 / ON / OFF`** — `설정` 바 맨 오른쪽 버튼. 누를 때마다 `자동 → ON → OFF → 자동`으로 돌고, `자동`(기본)은 600dp 이상에서만 2분할, `ON`은 화면 폭과 관계없이 항상 2분할, `OFF`는 큰 화면에서도 1화면으로 봅니다. 고른 값과 모드는 저장됩니다.
  - `1화면 대시보드` 모드에서는 지금처럼 한 화면 대시보드를 씁니다.
  - 좁은 폰(393dp)에서 `설정` 바는 기존 여섯 버튼이 그대로 보이고 `태블릿: 자동` 버튼이 오른쪽에 살짝 걸쳐 있어 옆으로 밀면 나옵니다. 폴드 펼침·태블릿 가로에서는 일곱 버튼이 한눈에 들어옵니다.

## 3. LTE / 5G — 실시간 셀 정보 · 속도 측정 · 플로팅 창

![LTE/5G 탭(어두운·밝은 테마)과 속도 측정 진행·중지, 플로팅 신호 창](docs/guide_2_signal.png)

*그림 3/8 — LTE/5G 탭(어두운·밝은 테마) · 하단 `발열: 정상` 배지 · 속도 측정 진행/중지 · 플로팅 신호 창*

- **① LTE 셀 정보** — `RSRP`·`SINR`·`RSRQ`·`PCI`를 큰 숫자로, 오른쪽 막대로 세기까지. `CA`는 주파수 묶음(캐리어 집성)이 걸렸다는 배지, `양호`·`보통`·`약함`은 RSRP 품질입니다. 아래 8칸은 `Band`·`EARFCN`·`eNB-Cell`·`CQI`·`PLMN`·`TAC`·`BW`·`네이버 PCI`. **나쁜 신호는 빨간 숫자**입니다 — `RSRP` −110 dBm 이하, `SINR` −2 dB 이하, `RSRQ` −18 dB 이하(경계값 포함)일 때 그 숫자만 빨갛게 바뀌고, 기준보다 좋은 값은 카드 색 그대로입니다. 위젯·플로팅 창의 수치 줄도 같은 기준을 씁니다. 카드에 `-`·`N/A`로 비는 칸은 기기·모뎀·망이 값을 주지 않는 항목이고, 그 뜻은 **LTE 카드 맨 아래 한 줄** `N/A = 미지원 (RI는 공개 API 없음 · BW는 기기 보고값 기준)`로만 남겼습니다(v3.33에서 5G NR 카드 아래 세 줄 안내는 없앴고, v3.49에서 `BW` 안내를 덧붙였습니다). **`BW`는 CA가 걸려 있어도 주 셀 기준입니다**(v3.43·v3.47·v3.48) — `PhysicalChannelConfig`에서 `EARFCN`이 같고 `CONNECTION_PRIMARY_SERVING`인 셀을 먼저 고르고, 기종이 `ServiceState.cellBandwidths`만 줄 때는 CA 여부와 상관없이 목록의 첫 번째 유효 LTE 값(보통 주 셀)을 씁니다. 예전에는 CA 보조 셀의 `20 MHz`가 주 셀 `10 MHz` 자리에 뜨거나 `-`로 비었습니다. 그래도 `BW`는 기기 OS·모뎀 펌웨어가 안드로이드 공개 API로 보고해 주는 값을 그대로 쓰는 것이라, 기기가 다른 값(예: `[20000]`)만 보고하면 Debug screen의 실제 대역폭(`10 MHz`)과 어긋날 수 있습니다. 그래서 **v3.49·v3.50**부터 값이 들어온 출처만 **`BW 참고:`**로 한 줄 더 보여 줍니다. **v3.52**부터는 약자 대신 원래 이름으로 적고 값을 **MHz**로 옮겨 보여 줍니다 — `CellIdentity`=`CellIdentityLte.bandwidth`, `PhysicalChannel`=`PhysicalChannelConfig`, `ServiceState`=`ServiceState.getCellBandwidths()`(예: `BW 참고: CellIdentity=10 MHz · ServiceState=[20, 10, 100] MHz`, `PhysicalChannel=[2500/289/P/10] MHz`). kHz 원본값은 1000으로 나눠 MHz로 적으며(`10000`→`10`, `100000`→`100`, `1400`→`1.4`), 기기가 주지 않은 값(`UNAVAILABLE`)은 항목마다 `-`로 표시합니다(예: `ServiceState=[-, 10] MHz`). 세 출처가 모두 비어 있으면 이 줄은 나오지 않습니다.
- **② 5G NR** — `SA`(단독망)와 `NSA`(LTE와 함께)를 배지로 구분하고, 같은 모양의 8칸(`Band`·`NR-ARFCN`·`gNB-Cell`·`CQI`·`PLMN`·`TAC`·`BW`·`네이버 PCI`)을 보여 줍니다. 표시되는 항목은 칩셋(퀄컴/엑시노스 등), LTE모드, 5G모드(SA/NSA), 공동망 여부 등에 따라 달리 표시될 수 있습니다.
- **③ 속도 측정 · 플로팅 · 전환 · 현장 버튼** — `플로팅`은 다른 앱(지도·갤러리) 위에 신호 창을 띄웁니다. `LTE/5G 전환 ↗`은 네트워크 설정 화면을 열어 주고(앱이 모드를 바꾸지는 않습니다). **v3.35부터 이 두 약은 `Field Tool` 머리글 바로 아래 `설정` 바 안에 있습니다.** 맨 아래 현장 테스트 카드는 **v3.34**부터 맨 윗줄에 `속도 측정 / 측정 시작` 버튼과 `지연시간`·`다운로드 ↓`·`업로드 ↑` 수치, `Fast.com ↗` 약을 나란히 두고, 그 아래 **`통화테스트` · `히든메뉴` · `디버그`** 3버튼 한 줄과 `ESS ↗`·`NTOSS ↗`·`MNMS ↗` 3버튼 한 줄을 3등분으로 놓습니다. **`통화테스트`**는 `150`으로 바로 발신(`CALL_PHONE` 권한), **`히든메뉴`**(부제 `319712358*`, `작게`에서는 `히든`)는 전화 앱 다이얼러에 `319712358*`를 채워 열기만 하고(권한 없음, 통화를 걸지 않음), **`디버그`**는 같은 방식으로 `*123456`을 채워 엽니다. **v3.46**에서 예전 가운데 `통화종료` 버튼을 `히든메뉴`로 바꿨습니다. 측정 중에는 버튼이 빨간 **`측정 중지`**(부제 `측정 중...`)로 바뀌고, 그 아래 진행 상태 띠에 `측정 중: 다운로드... (3/10초)`·`측정 중: 업로드... (4/6초)`처럼 지난 초가 1초마다 올라갑니다(**v3.39**). **`측정 중지`**를 누르면 진행 중인 다운로드·업로드를 바로 끊고, 이미 잰 앞 단계 수치(지연시간·다운로드 등)는 그대로 둔 채 `측정 중지됨`으로 마무리합니다. 다시 `속도 측정`을 누르면 새로 시작합니다. `Fast.com`·`ESS`·`NTOSS`·`MNMS` 버튼은 길게 눌러 이름과 주소를 편집 할 수 있습니다(기본 이름과 주소 표시는 그대로).
- **④ `발열: 정상` 배지 (v3.39)** — 배터리 띠 오른쪽 끝에 기기 발열 단계를 보여 줍니다(`정상` 초록 · `약함` 노랑 · `보통` 주황 · `심각` 빨강, 기기가 단계를 주지 않으면 `발열: 확인 불가` 회색). 왼쪽에는 `충전 중 (AC) · 4.23 V · 1,276 mA · 5.4 W · 81% 38°C`가 나옵니다.

## 4. WIFI / LAN — Wi-Fi · 유선랜 · 핑

![WIFI/LAN 탭의 Wi-Fi·유선랜 카드와 핑 테스트](docs/guide_3_wifi.png)

*그림 4/8 — Wi-Fi · 유선랜 · 핑 테스트(어두운·밝은 테마)*

- **① Wi-Fi 카드** — `RSSI`와 `IP`를 맨 윗줄에, 아래에 `서브넷`·`게이트웨이`·`DNS`. 머리글의 `설정 ↗`으로 그 망의 Wi-Fi 설정 화면을 바로 엽니다.
- **② 유선랜** — 꽂힌 케이블(`eth0`)의 상태·IP·서브넷·게이트웨이·DNS. 빠지면 `케이블 미연결`로 바뀌고, `설정 ↗`은 삼성에서 연결 설정을 엽니다.
- **③ 핑 테스트** — `핑 1·게이트웨이`(자동)·`핑 2·DNS`(지금 망의 DNS를 따라감)·`핑 3·구글`에 6회씩 보내고 `응답 6/6 · 평균 14.2 ms · 손실 0%`로 알려 줍니다. `현재 IP` 배지와 `주소 편집`으로 대상을 바꿉니다.

## 5. 주소검색 — 지도 바로열기 · 구글 시트

![주소검색 탭의 바로열기·구글 시트·검색 결과와 바로열기 위젯·미니 팝업](docs/guide_4_search.png)

*그림 5/8 — 주소검색 탭(어두운·밝은 테마) · 시트 미연결 화면 · `주소 바로열기` 위젯 투명도 90/70/50/30%(어두운·밝게) · 미니 입력 팝업*

- **① 바로열기 (v3.40·v3.48)** — 주소를 넣고 `지도 ↗`를 누르면 네이버지도로 그 자리를 엽니다. `지도 ↗`를 길게 누르면 다른 지도 앱(어플)을 선택할 수 있습니다. **v3.48**부터 `NTOSS 지도` 바로가기 버튼을 없애고 `지도 ↗` 하나만 남겼습니다. **v3.40**부터 구글 시트를 연결하지 않아도 이 줄이 늘 보이고, 예시 주소 문구(`예: OO시 OO동 123`)는 없앴습니다 — 입력칸에는 `바로열기 주소 입력` 안내만 보이며, **빈칸일 때** `지도 ↗`를 누르면 지금 위치의 주소를 자동으로 씁니다(주소가 없을 때만 안내 토스트).
- **② 구글 시트 연결** — 시트 링크를 넣으면 `구글 시트 연결됨 (편집 가능)`이 됩니다. `새로고침`·`시트 변경`, 탭마다 `전체 48`·`1번 시트 24`처럼 토글해 여러 탭을 함께 검색합니다. Apps Script 주소와 함께 PIN을 정해 두었다면 `시트변경` 창에 PIN도 넣고 `연결`하면 **v3.42**부터 `새로고침`·조회(`doGet`)에도 같은 PIN을 보냅니다.
- **③ 검색과 행 편집** — 두 글자부터 `검색`, 결과는 50건씩 `더 보기`(검색 전 미리보기는 20건). `+ 추가`와 카드의 `수정`은 시트에 바로 씁니다. 전화번호는 노란 굵은 글씨이고 누르면 전화 앱에 번호가 뜹니다.
- **④ 홈 화면 `Field Tool 주소 바로열기` 위젯 (v3.36 · v3.37 슬림화 · v3.40 테마·투명도)** — 바탕화면에 추가하면 최근 입력한 주소가 한 줄로 보이고, 오른쪽 `지도 ↗`(초록)로 바로 엽니다(**v3.48**부터 `지도 ↗` 하나만 남김). 기본은 **3×1**이고 **가로로만**(3×1 ↔ 4×1 ↔ 5×1) 크기를 조절할 수 있습니다(길게 눌러 크기 조절, 세로 조절은 막혀 있음). **v3.37**부터 홈 화면 1칸 세로를 꽉 채우지 않고, 바깥 어두운 띠 **56dp**·안쪽 파란 테두리 **48dp** 고정 높이로 칸 가운데에 놓여 위아래가 약 9dp씩 비는 슬림한 한 줄 바가 됐습니다(실기기 폭 360dp에서 약 6.4:1). 저장된 주소가 없으면 **`바로열기 주소 입력`**(v3.40 — 예시 주소 문구 제거) 회색 안내 문구가 보입니다. **v3.40**부터 본 앱의 `밝게/어둡게` 테마를 그대로 따르고, 배경 투명도는 바로열기 팝업의 `투명도` 약과 같은 값(`90% · 70% · 50% · 30%`)을 씁니다.
  - **주소 칸**을 누르면 앱 전체 대신 **미니 입력 팝업**(`바로열기 주소 입력` · `투명도 90%` · 입력칸 · `붙여넣기`(클립보드 첫 글씨) · `지우기` · `지도 ↗`)이 뜹니다. 키보드가 바로 올라오고, 바깥 영역을 누르면 닫힙니다. **v3.40**부터 팝업은 자기만의 빈 작업에서 떠서 뒤에 있던 본 앱이 함께 올라오지 않고, 최근 앱 목록에도 남지 않습니다.
  - **`투명도 90%` 약 (v3.40)** — 누를 때마다 `90% → 70% → 50% → 30% → 90%`로 돌고, 바탕화면의 `주소 바로열기` 위젯과 `신호` 위젯 배경 투명도까지 함께 바뀝니다(주소·버튼 글씨는 선명하게 남습니다). 팝업과 두 위젯 모두 본 앱의 `밝게/어둡게` 테마를 따릅니다. **v3.41**부터는 `신호` 위젯 쪽에서 투명도를 바꿔도 `주소 바로열기` 위젯 배경 투명도가 **즉시 함께** 바뀝니다(앱 안 위젯 편집의 투명도 순환도 마찬가지).
  - `지도 ↗`를 누르면 입력한 주소가 있을 때 저장하고 위젯을 **즉시** 바꾼 뒤, 앱에서 고른 지도 앱(기본 네이버지도)을 엽니다. 입력칸이 빈칸이면 지금 위치 주소를 씁니다(v3.40). 위젯의 `지도 ↗`는 팝업 없이 바로 실행하고(저장된 주소가 없으면 지금 위치 주소), 실패하면 토스트로 알립니다.
  - **v3.37**부터 홈 화면에 위젯을 고를 때 앱 아이콘 대신 **실제 위젯 모양 미리보기**가 보입니다 — 주소 바로열기 위젯과 신호 위젯 둘 다 `previewLayout`(실제 레이아웃, Android 12 이상)과 `previewImage`(미리보기 그림)를 넣었습니다.
- **⑤ 공유로 받은 NTOSS 링크 → 네이버지도 위치 마커 (v3.25.1 → v3.42)** — 메신저에서 **NTOSS `applink` 링크**(`https://ntoss.lguplus.co.kr/applink?nx=…&ny=…&nt=…`)를 **`공유 → Field Tool`** 로 보내면, 앱이 `nx`(또는 `mx`)·`ny`(또는 `my`)·`nt`만 뽑아 **네이버지도 위치 마커**(`nmap://place?lat=…&lng=…&name=…`)로 엽니다. **v3.42**부터 자동차 길안내 대신 그 좌표에 **핀을 꽂은 지도 화면**이 열리고, 링크에 시설 이름(`nt`)이 없으면 기본 이름 **`지정 위치`** 로 핀을 찍습니다(네이버지도 앱이 없으면 웹 지도로). 링크가 아니거나 좌표가 범위 밖이면 `NTOSS 좌표 링크가 아닙니다` 토스트만 띄웁니다.

> 편집(추가·수정)까지 쓰려면 구글 시트에 Apps Script(`Code.gs`)를 배포해 `/exec` 주소를 넣어야 합니다. 시트 링크(공유 주소)만 넣으면 읽기 전용입니다. 순서와 코드는 아래 [구글 시트 연동 방법](#6-구글-시트-연동-방법--읽기-전용--apps-script-웹-앱)에 정리해 두었습니다.

## 6. 구글 시트 연동 방법 — 읽기 전용 · Apps Script 웹 앱

`주소검색` 탭은 구글 시트에 정리한 주소 목록을 읽어 검색합니다. **검색만 할 때는 시트 공유 링크 하나로 충분**하고, 앱의 `+ 추가`·`수정`으로 **시트에 바로 쓰기까지 하려면 Apps Script 웹 앱**을 한 번 배포해 그 주소를 넣습니다.

### 방법 1. 검색만 쓰기 (읽기 전용)

1. 구글 시트 오른쪽 위 `공유`를 눌러 **`링크가 있는 모든 사용자`(뷰어)** 로 바꾸고 링크를 복사합니다.
2. Field Tool `주소검색` 탭의 `시트변경`에 복사한 주소를 붙여넣고 `연결`을 누릅니다. 상태 카드에 `구글 시트 연결됨 (읽기 전용)`으로 표시됩니다.

- **1행이 항목 이름표**로 쓰입니다. `이름 | 주소 | 비밀번호 | 특이사항`처럼 칸 수는 몇 칸이든 되고, 1행에 적은 글자가 그대로 카드와 `+ 추가`·`수정` 창의 이름표로 나옵니다. 1행이 비어 있으면 앞 네 칸이 기본 이름표(`이름·주소·비밀번호·특이사항`)로 채워집니다.
- **시트(탭) 이름에는 제한이 없습니다.** `주소`·`비밀번호` 같은 이름이어야 한다는 규칙이 없고, 탭이 몇 개든 모든 탭을 한꺼번에 검색합니다. 탭마다 칸 수와 머리글 글자가 달라도 됩니다.
- 시트 링크만 넣으면 **읽기 전용**이라 `+ 추가`·`수정` 버튼이 나오지 않습니다. 앱에서 고쳐 시트에 저장까지 하려면 아래 방법 2를 쓰세요.

### 방법 2. 앱에서 `+ 추가` · `수정`까지 쓰기 (편집 가능)

> **PC 브라우저에서 진행하세요.** 모바일 구글 시트 앱에는 **확장 프로그램 → Apps Script** 메뉴가 없습니다. (한 번 배포해 두면 이후 앱에서는 폰으로 바로 추가·수정이 됩니다.)

1. 자료가 들어 있는 구글 시트를 열고, 상단 메뉴 **`확장 프로그램` → `Apps Script`** 를 엽니다.
2. 편집기에 있는 기존 내용을 모두 지우고, 아래 접이식 코드를 펼쳐 복사한 뒤 그대로 붙여넣고 저장(`Ctrl+S`)합니다.
3. 오른쪽 위 **`배포` → `새 배포`** 를 누르고, 유형 선택(톱니)에서 **`웹 앱`** 을 고릅니다. 설명은 `Field Tool`, **다음 사용자로 실행: `나`**, **액세스 권한: `모든 사용자`** 로 두고 `배포`를 누릅니다. 처음 한 번은 `액세스 승인` → 계정 선택 → `고급` → `안전하지 않은 페이지로 이동` → `허용`을 거칩니다.
4. 생성된 **웹 앱 주소**(`https://script.google.com/macros/s/.../exec`)를 복사해 Field Tool `주소검색` 탭의 `시트변경`에 붙여넣고 `연결`을 누릅니다(PIN을 정했다면 PIN 칸에도 같은 값). 상태 카드가 `구글 시트 연결됨 (편집 가능)`으로 바뀝니다.

> - 코드의 `var EDIT_PIN = '';`에 값을 넣으면 앱의 `시트변경` 창에 같은 PIN을 입력해야 저장됩니다. 비워 두면 주소를 아는 사람은 누구나 추가·수정할 수 있습니다. **v3.42**부터는 `var READ_PIN_REQUIRED = true;`로 바꾸면 **목록 조회(`doGet`)에도 같은 PIN이 있어야** 열리며, 앱은 `시트변경` 창에 한 번 넣어 둔 PIN을 조회 주소 끝에 `?pin=…`으로 보냅니다. 기본값 `false`는 예전처럼 PIN 없이 읽히고, `EDIT_PIN`이 비어 있으면 이 값과 상관없이 열립니다(예전 `var PIN` 이름도 함께 읽습니다).
> - 코드나 PIN을 바꾼 뒤에는 `배포` → `배포 관리` → 수정(연필) → `버전: 새 버전`으로 **다시 배포**해야 반영됩니다.
> - `모든 사용자` 액세스는 `/exec` 주소를 아는 사람이면 목록을 볼 수 있으니, 시트 원본의 공유 범위와 함께 관리하세요.

<details>
<summary>Apps Script 코드 (Code.gs) 펼쳐서 복사하기</summary>

```javascript
/**
 * Field Tool — 구글 시트 읽기 · 추가 · 수정 웹앱 (삭제 없음)
 * ============================================================
 *
 * 【설치 순서】
 *  1. 자료가 들어 있는 구글 시트를 연다.
 *  2. 메뉴 확장 프로그램 〉 Apps Script 를 연다.
 *  3. 편집기의 내용을 모두 지우고 이 파일 내용을 그대로 붙여넣는다.
 *  4. 저장(Ctrl+S) 한다.
 *  5. 오른쪽 위 배포 〉 새 배포 〉 유형 선택(톱니) 〉 웹 앱
 *       - 설명: Field Tool
 *       - 다음 사용자로 실행: 나
 *       - 액세스 권한: 모든 사용자
 *     〉 배포 를 누르고 권한을 허용한다.
 *  6. 나오는 웹 앱 URL(https://script.google.com/macros/s/…/exec)을 복사한다.
 *  7. Field Tool 앱 〉 검색 탭 〉 시트변경 에 붙여넣고 연결한다.
 *
 * 【시트 모양】
 *  - 1행 머리글: `이름 | 주소 | 비밀번호 | 특이사항` 처럼 **몇 칸이든** 된다. v3.7.
 *    탭마다 칸 수가 달라도 되고(4칸·5칸·6칸…), 앱이 그 칸 수 그대로 카드·`+ 추가`·`수정` 창을 그린다.
 *  - 머리글 글자는 **탭마다 따로** 앱으로 보내(`tabHeaders`), 앱 카드·`+ 추가`·`수정` 창의
 *    이름표가 시트에 적힌 대로 나온다(예: `이름 / 주소 / 전화번호 / 비고 / 담당 / 연락처`).
 *  - 오른쪽 끝의 빈 머리글 칸은 보내지 않는다(실수로 생긴 빈 열이 카드에 끼지 않게).
 *  - 1행이 통째로 비어 있거나 이름을 몇 개만 적었으면, 1~4번째 칸에 자료가 있는 만큼
 *    `이름·주소·비밀번호·특이사항` 기본 이름으로 채워 보여 준다(5칸째부터는 적힌 이름만).
 *  - 시트(탭)는 몇 개든 된다. 앱은 모든 탭을 한꺼번에 받아 검색한다.
 *
 * 【PIN】
 *  - 아래 EDIT_PIN 을 비워 두면 누구나(주소를 아는 사람) 추가·수정할 수 있다.
 *  - '1234' 처럼 정해 두면 앱의 시트변경 창에 같은 PIN 을 넣어야 저장(POST)된다.
 *  - READ_PIN_REQUIRED 를 true 로 바꾸면 조회(GET)도 같은 PIN 이 있어야 열린다(v3.42).
 *    기본값 false — 예전처럼 읽기는 PIN 없이 열린다. EDIT_PIN 이 비어 있으면 이 값과 상관없이 열린다.
 *  - PIN 을 바꾸면 배포 〉 배포 관리 〉 수정 〉 새 버전으로 다시 배포해야 반영된다.
 *  - 예전 코드에서 `var PIN = '...'` 에 값을 적어 두었다면 그 값을 EDIT_PIN 으로 옮긴다.
 */

/** 저장(POST)·조회(GET)에 쓰는 PIN. 비우면 확인하지 않는다. (예전 이름 PIN) */
var EDIT_PIN = '';

/** 조회(GET)에도 EDIT_PIN 과 같은 PIN 을 요구할지. 기본 false — 예전처럼 PIN 없이 읽힌다. */
var READ_PIN_REQUIRED = false;

/** 1행 머리글이 없을 때 쓰는 기본 이름표. */
var HEADERS = ['이름', '주소', '비밀번호', '특이사항'];

/** 한 번에 돌려줄 최대 줄 수(너무 많으면 앱이 느려진다). */
var MAX_ROWS = 8000;

/** 읽고 쓰는 최대 칸 수 — 오른쪽에 실수로 만든 빈 열까지 따라가지 않게 한다. */
var MAX_COLUMNS = 30;

/**
 * 읽기 — 모든 탭의 모든 줄을 `{ ok, tabs, tabHeaders, rows }`로 돌려준다.
 * 앱은 이 주소를 GET으로 부른다.
 *
 * v3.42 — `READ_PIN_REQUIRED = true`이면 같은 PIN을 보낸 요청만 읽게 한다(앱은 `?pin=…`으로 보냄).
 */
function doGet(e) {
  try {
    var params = readParams(e);
    var pin = configuredPin();
    if (READ_PIN_REQUIRED && pin && String(params.pin || '').trim() !== pin) {
      return respond({ ok: false, error: 'PIN이 맞지 않습니다.' });
    }
    return respond(readAll());
  } catch (err) {
    return respond({ ok: false, error: '시트를 읽지 못했습니다: ' + errorText(err) });
  }
}

/**
 * 쓰기 — `action=add` 또는 `action=update`.
 * 저장한 뒤 최신 전체 목록을 `{ ok, tabs, tabHeaders, rows }`로 돌려준다.
 * 앱은 POST 뒤에 오는 302 주소를 GET으로 한 번 더 불러 이 JSON을 받는다.
 */
function doPost(e) {
  var lock = LockService.getScriptLock();
  var locked = false;
  try {
    locked = lock.tryLock(15000);
    if (!locked) {
      return respond({ ok: false, error: '다른 사람이 저장 중입니다. 잠시 뒤 다시 시도해 주세요.' });
    }
    var params = readParams(e);

    var pin = configuredPin();
    if (pin && String(params.pin || '').trim() !== pin) {
      return respond({ ok: false, error: 'PIN이 맞지 않습니다.' });
    }

    var action = String(params.action || '').toLowerCase();
    if (action === 'add') {
      addRow(params);
    } else if (action === 'update') {
      updateRow(params);
    } else {
      return respond({ ok: false, error: '알 수 없는 요청입니다: action=' + action });
    }

    return respond(readAll());
  } catch (err) {
    return respond({ ok: false, error: '시트에 저장하지 못했습니다: ' + errorText(err) });
  } finally {
    if (locked) lock.releaseLock();
  }
}

// ------------------------------------------------------------------ 읽기

/** 모든 탭을 읽어 `{ ok: true, version: 3, tabs, tabHeaders, rows }`로. */
function readAll() {
  var book = SpreadsheetApp.getActiveSpreadsheet();
  var sheets = book.getSheets();
  var tabs = [];
  var tabHeaders = {};
  var rows = [];

  for (var i = 0; i < sheets.length; i++) {
    var sheet = sheets[i];
    var tabName = sheet.getName();
    tabs.push(tabName);

    var lastRow = sheet.getLastRow();
    // 머리글 줄은 자료가 없어도(빈 시트·머리글만 있는 시트) 읽어 탭 이름표로 보낸다.
    var headerRow = lastRow >= 1 ? readHeaderRow(sheet) : [];
    // 1행에 이름 몇 개만 적힌 4칸 시트도 네 칸을 다 보여 준다(자료가 있는 칸 수까지만).
    var labels = headerLabels(headerRow, Math.min(sheet.getLastColumn(), HEADERS.length));
    tabHeaders[tabName] = labels;
    var width = headerWidth(sheet);

    if (lastRow < 2) continue; // 머리글만 있거나 빈 시트

    var cols = headerColumns(headerRow);
    var values = sheet.getRange(1, 1, lastRow, width).getDisplayValues();

    for (var r = 1; r < values.length; r++) {
      var line = values[r];
      // 1행 머리글과 같은 수의 칸을 그대로 담는다(4칸이든 6칸이든).
      var cells = [];
      var empty = true;
      for (var c = 0; c < labels.length; c++) {
        var text = cell(line, c);
        cells.push(text);
        if (text) empty = false;
      }
      if (empty) continue; // 통째로 빈 줄
      rows.push({
        tab: tabName,
        row: r + 1,
        // 옛 앱(v3.6 이하)을 위한 네 칸 — 지금도 같은 자리를 채워 둔다.
        name: cell(line, cols.name),
        address: cell(line, cols.address),
        password: cell(line, cols.password),
        note: cell(line, cols.note),
        // v3.7 — 1행 머리글 순서 그대로의 모든 칸.
        values: cells
      });
      if (rows.length >= MAX_ROWS) break;
    }
    if (rows.length >= MAX_ROWS) break;
  }

  return {
    ok: true,
    version: 3,
    tabs: tabs,
    tabHeaders: tabHeaders,
    rows: rows,
    pinRequired: !!configuredPin()
  };
}

/**
 * 지금 정해 둔 PIN — EDIT_PIN(예전 이름 PIN도 함께 읽는다). 앞뒤 공백은 지우고, 없으면 ''.
 */
function configuredPin() {
  var value = (typeof EDIT_PIN !== 'undefined' && EDIT_PIN) ? EDIT_PIN : '';
  if (!value && typeof PIN !== 'undefined' && PIN) value = PIN;
  return String(value).trim();
}

/** 이 시트에서 읽을 칸 수 — 1행 머리글이 있으면 그 끝까지, 최소 네 칸, 최대 MAX_COLUMNS. */
function headerWidth(sheet) {
  return Math.min(Math.max(sheet.getLastColumn(), HEADERS.length, 1), MAX_COLUMNS);
}

/** 1행을 넓게 읽는다(머리글 글자 확인용). */
function readHeaderRow(sheet) {
  return sheet.getRange(1, 1, 1, headerWidth(sheet)).getDisplayValues()[0];
}

/**
 * 앱에 보낼 **탭별 1행 머리글 이름** — 적힌 그대로, **칸 수 그대로**(v3.7).
 *
 * 오른쪽 끝의 빈 칸은 덜어 낸다(실수로 만든 빈 열). 중간의 빈 칸은 자리를 지키도록
 * 앞 네 칸은 `이름·주소·비밀번호·특이사항`, 그 뒤는 `열 5`처럼 채운다.
 * 1행이 통째로 비어 있으면 기본 네 칸을 돌려준다.
 *
 * @param floorCount 1행에 이름을 몇 개만 적어 두었을 때(예: `이름`만) 최소 이만큼은 칸을 보여 준다.
 *   호출하는 쪽이 `min(자료가 있는 마지막 열, 4)`를 넘긴다 — 1~4번째 칸에 자료가 있는데
 *   이름을 덜 적었다면 기본 이름으로 채워 네 칸을 다 보여 주고, 5칸째부터는 적힌 이름만 따른다.
 */
function headerLabels(headerRow, floorCount) {
  var labels = [];
  for (var i = 0; i < headerRow.length && i < MAX_COLUMNS; i++) {
    labels.push(String(headerRow[i] || '').trim());
  }
  while (labels.length && !labels[labels.length - 1]) labels.pop();
  if (!labels.length) return HEADERS.slice();
  var minimum = Math.min(floorCount || 0, HEADERS.length);
  while (labels.length < minimum) labels.push(HEADERS[labels.length]);
  for (var j = 0; j < labels.length; j++) {
    if (!labels[j]) labels[j] = j < HEADERS.length ? HEADERS[j] : ('열 ' + (j + 1));
  }
  return labels;
}

/**
 * 1행에서 `이름/주소/비밀번호/특이사항` 칸 위치를 찾는다(옛 앱·CSV 호환용).
 *
 * 하나도 없으면 1~4번째 칸을 그대로 쓴다(머리글 없는 시트).
 * 일부만 있으면 없는 칸은 남은 자리 중 앞에서부터 채운다.
 */
function headerColumns(headerRow) {
  var keys = ['name', 'address', 'password', 'note'];
  var found = {};
  var hits = 0;

  for (var i = 0; i < headerRow.length && i < 50; i++) {
    var label = String(headerRow[i] || '').replace(/\s/g, '');
    for (var k = 0; k < HEADERS.length; k++) {
      if (label === HEADERS[k].replace(/\s/g, '') && found[keys[k]] === undefined) {
        found[keys[k]] = i;
        hits++;
      }
    }
  }

  if (hits === 0) return { name: 0, address: 1, password: 2, note: 3 };

  var used = {};
  for (var key in found) used[found[key]] = true;
  for (var k2 = 0; k2 < keys.length; k2++) {
    if (found[keys[k2]] === undefined) {
      for (var slot = 0; slot < HEADERS.length + 4; slot++) {
        if (!used[slot]) {
          found[keys[k2]] = slot;
          used[slot] = true;
          break;
        }
      }
    }
  }
  return found;
}

function cell(row, index) {
  if (index === undefined || index === null || index < 0 || index >= row.length) return '';
  var value = row[index];
  if (value === null || value === undefined) return '';
  return String(value).trim();
}

/** 칸 값 하나를 글자로 — null·undefined는 빈 문자열, 앞뒤 공백은 지운다. */
function textOf(value) {
  if (value === null || value === undefined) return '';
  return String(value).trim();
}

// ------------------------------------------------------------------ 쓰기

/** 새 줄을 맨 아래에 더한다. */
function addRow(params) {
  var book = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = pickSheet(book, params.tab);
  ensureHeader(sheet);
  var row = Math.max(sheet.getLastRow(), 1) + 1;
  writeRow(sheet, row, params);
}

/** 지정한 줄(row)의 칸을 고친다. */
function updateRow(params) {
  var book = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = pickSheet(book, params.tab);
  var row = parseInt(params.row, 10);
  var lastRow = sheet.getLastRow();
  if (!row || row < 2 || row > lastRow) {
    throw new Error('수정할 줄(' + params.row + ')이 없습니다. 새로고침한 뒤 다시 시도해 주세요.');
  }
  ensureHeader(sheet);
  writeRow(sheet, row, params);
}

/** 탭 이름으로 시트를 찾는다. 이름이 비면 첫 번째 시트. */
function pickSheet(book, tabName) {
  var name = String(tabName || '').trim();
  if (name) {
    var found = book.getSheetByName(name);
    if (found) return found;
    throw new Error('시트 "' + name + '"를 찾을 수 없습니다.');
  }
  return book.getSheets()[0];
}

/** 빈 시트면 머리글을 1행에 써 두고, 칸 위치를 돌려준다. */
function ensureHeader(sheet) {
  if (sheet.getLastRow() === 0) {
    sheet.getRange(1, 1, 1, HEADERS.length).setValues([HEADERS]);
    return { name: 0, address: 1, password: 2, note: 3 };
  }
  return headerColumns(readHeaderRow(sheet));
}

/**
 * 한 줄을 쓴다(v3.7 — 칸 수가 몇 개든).
 *
 * 앱이 `values`(1행 머리글 순서 그대로의 모든 칸)를 보내면 **칸 수만큼 그대로** 쓰고,
 * 옛 앱처럼 `name·address·password·note`만 보내면 머리글 이름으로 찾은 네 칸에 쓴다.
 * 나머지 칸(메모·수식 등)은 그대로 둔다. 머리글 수보다 값이 많으면 그만큼 열을 늘려 쓴다.
 */
function writeRow(sheet, row, params) {
  var headerRow = readHeaderRow(sheet);
  var cols = headerColumns(headerRow);
  var labels = headerLabels(headerRow, Math.min(sheet.getLastColumn(), HEADERS.length));
  var incoming = parseValues(params);

  var width = Math.max(sheet.getLastColumn(), HEADERS.length, labels.length, 1);
  if (incoming) width = Math.max(width, incoming.length);
  width = Math.min(width, MAX_COLUMNS);
  if (width > sheet.getMaxColumns()) {
    sheet.insertColumnsAfter(sheet.getMaxColumns(), width - sheet.getMaxColumns());
  }

  var next = [];
  if (row <= sheet.getLastRow()) {
    var current = sheet.getRange(row, 1, 1, width).getValues()[0];
    for (var i = 0; i < width; i++) next.push(current[i] === null || current[i] === undefined ? '' : current[i]);
  } else {
    for (var j = 0; j < width; j++) next.push('');
  }

  if (incoming) {
    for (var v = 0; v < incoming.length && v < width; v++) next[v] = textOf(incoming[v]);
  } else {
    next[cols.name] = textOf(params.name);
    next[cols.address] = textOf(params.address);
    next[cols.password] = textOf(params.password);
    next[cols.note] = textOf(params.note);
  }

  sheet.getRange(row, 1, 1, width).setValues([next]);
}

/**
 * 앱이 보낸 `values`(모든 칸)를 읽는다 — 폼 인코딩이면 JSON 문자열, JSON 본문이면 배열 그대로.
 * 없으면 `null`(옛 앱 — 네 칸만 보냄).
 */
function parseValues(params) {
  var raw = params.values;
  if (raw === undefined || raw === null || raw === '') return null;
  if (Object.prototype.toString.call(raw) === '[object Array]') return raw;
  if (typeof raw === 'string') {
    try {
      var parsed = JSON.parse(raw);
      if (Object.prototype.toString.call(parsed) === '[object Array]') return parsed;
    } catch (ignore) {
      // 배열이 아니면 옛 앱처럼 네 칸으로 쓴다.
    }
  }
  return null;
}

// ------------------------------------------------------------------ 도우미

/** 폼 인코딩(e.parameter)과 JSON 본문을 모두 받아 준다. */
function readParams(e) {
  var params = {};
  var key;
  if (e && e.parameter) {
    for (key in e.parameter) {
      if (Object.prototype.hasOwnProperty.call(e.parameter, key)) params[key] = e.parameter[key];
    }
  }
  if (e && e.postData && e.postData.contents) {
    var type = String(e.postData.type || '');
    if (type.indexOf('application/json') >= 0) {
      try {
        var body = JSON.parse(e.postData.contents);
        for (key in body) {
          if (params[key] === undefined && body[key] !== null && body[key] !== undefined) {
            params[key] = body[key];
          }
        }
      } catch (ignore) {
        // 폼 인코딩으로 이미 받았으면 그대로 쓴다.
      }
    }
  }
  return params;
}

function errorText(err) {
  if (!err) return '알 수 없는 오류';
  if (err.message) return err.message;
  return String(err);
}

function respond(payload) {
  return ContentService
    .createTextOutput(JSON.stringify(payload))
    .setMimeType(ContentService.MimeType.JSON);
}
```

</details>

### FAQ — 왜 OneDrive 엑셀 링크 공유 대신 구글 시트(`제한됨` + PIN)를 쓰나요?

- **읽기 전용 링크는 수정·추가가 안 되고, 링크가 새면 파일 전체가 열립니다.** OneDrive 엑셀을 링크로 공유하면 보기만 하거나, 편집을 허용하면 받은 사람 누구나 값을 바꿀 수 있습니다. 링크가 유출되면 숨김 시트·옛 탭까지 파일 전체가 노출되고, 링크를 회수하지도 못해 다시 배포해야 하며, 편집 권한을 준 경우 데이터 훼손·보안 위험이 큽니다.
- **쓰기까지 하려면 설정이 무겁습니다.** OneDrive 엑셀에 앱에서 값을 추가·수정하려면 Power Automate(유료 HTTP 트리거)나 Microsoft Graph API(Azure 앱 등록·로그인)를 거쳐야 합니다.
- **그래서 구글 시트(`제한됨`) + Apps Script 문지기(`READ_PIN`)를 씁니다.** 시트 파일 본체는 `제한됨`으로 두어 공개 링크가 없고, Apps Script가 계정 권한으로만 읽고 씁니다. 조회(`doGet`)·저장(`doPost`) 모두 PIN을 확인하므로, PIN을 바꾸고 다시 배포하면 유출된 주소도 즉시 막을 수 있어 현장 공유에 더 안전하고 간편합니다.

## 7. 나침반 / 최적화 — 지도 나침반 · 기준선 · 기울기

![나침반/최적화 탭 — 지도 · 나침반 카드, 기울기와 0° 기준·초기화, 기준선 3개, 각도 입력](docs/guide_5_compass.png)

*그림 6/8 — v3.38 개편 `지도 · 나침반` 카드(기울기 숫자 · `0° 기준` · `초기화`) · 기준선 1·2·3 고정 · 길게 눌러 각도 입력*

- **① 지도 · 나침반 카드 (v3.38·v3.39 개편)** — 맨 윗줄 왼쪽에 `지도 · 나침반` 제목과 방위(`133° 남동(SE)`), 오른쪽에 **`기울기`** 제목(v3.39)과 `0° 기준`·`초기화` 버튼(v3.38)이 놓이고, 그 아래 양쪽에 방위와 같은 큰 글씨로 상하·좌우 기울기 숫자(`-6.2° +0.4°`)가 나옵니다. 두 영역 사이는 세로 구분선(v3.39)으로 나뉩니다. **`0° 기준`** 은 지금 자세를 0점으로 삼아 기울기 숫자를 다시 재고, **`초기화`** 는 그 0점을 되돌립니다.
- **② 진북 · 자북** — 지도 앱이 쓰는 진북과 센서의 자북 차이를 편각(한국 ≈ −8.9°)으로 맞춥니다. `진북 -8.8°`·`자북` 약으로 기준을 고르면 센서·지도 고리·`플로팅` 창이 모두 같은 기준을 따릅니다. v3.38에서 예전 `−5°`~`+5°` `직접 보정` 버튼 줄은 없앴습니다.
- **③ 지도 도구 — `위성 | 일반` · `정확도` · 확대** — 지도 바로 위 줄 왼쪽에 `위성 | 일반` 지도 전환과 **`정확도: 높음`**(센서 정확도)이 있고, 오른쪽에는 `플로팅`·`내 위치`·`−`·`+`(확대 18단계)가 있습니다. v3.38에서 별도 `각도계 · 기울기` 카드와 `사진 높이 측정` 카드는 없앴고, 기울기는 이 카드 안 숫자로 합쳤습니다(예전 배치에 남아 있던 두 카드는 업데이트할 때 자동으로 정리됩니다).
- **④ 기준 1·2·3** — 약을 **짧게** 누르면 지금 방위로 고정·해제, **길게** 누르면 다이얼을 눌러·끌어 각도를 잡거나 숫자(0~359°)로 넣습니다. 고정한 기준선은 보라·초록·하늘색 실선으로 지도 고리와 `플로팅` 나침반에 같이 그려집니다. **v3.48**부터 노란 기본선과 같은 굵기(`2.5dp`)·둥근 끝·갈매기 모양 화살표 머리로 통일되어, 색과 끝 반지름만 달리해 겹쳐도 서로 구분됩니다.

## 8. 불만콜 — 점검요청 양식 · 워터마크 사진 · OCR

![불만콜 탭의 5G 공동망 점검요청 양식과 워터마크 확대](docs/guide_6_complaint.png)

*그림 7/8 — `[5G 공동망 점검요청]` 양식(OCR 자동 인식 · 양식 복사) · 현장 워터마크 카메라 · 워터마크 확대*

- **① 측정 Debug Screen 캡쳐본 네 곳 — OCR 자동 인식** — `자사 내부`·`자사 외부`·`타사 내부`·`타사 외부`에 Debug Screen 캡쳐본이나 워터마크 사진을 넣으면, 글자를 읽어 아래 표의 `RSRP`·`SINR`·`PCI`·`Band` 칸을 채웁니다. 캡쳐본 없이 값 줄을 눌러 직접 수동 입력도 가능합니다.
- **② 자사 기준 / 타사기준(추정)** — 읽어 온 값은 눌러 고칩니다. `시공사`·`인프라팀` 중 켠 것과 요청 내용이 글에 붙고, `점검요청 양식 복사하기`로 붙여넣을 양식을 복사합니다.
- **③ 현장 워터마크 카메라** — `날짜·시간`·`지번주소`·`방위각·기울기`·`LTE 신호`·`5G 신호` 중 켠 항목과 한 줄 메모를 사진 위에 새깁니다. 모서리는 `위치: 왼쪽 위` 약으로 네 곳을 돌고, 사진은 `Pictures/FieldTool`에 저장됩니다.

---

## 9. 무선국 — 주소 핀 지도 · 방문 관리

**v3.43**에서 더한 여섯 번째 탭입니다. 주소 여러 줄을 붙여넣어 지도에 번호 핀으로 찍고, 현장을 돌며 `진행 / 합격 / 불합격`으로 표시합니다. 주소 목록과 좌표·메모는 폰 안에만 저장됩니다.

![무선국 탭 가이드](docs/guide_8_radio.png)

*그림 8/8 — 무선국 탭(그림은 v3.47 기준): `진행 / 합격 / 불합격` 토글(왼쪽부터 전체 ON · 합격 ON · 불합격 ON) · 다음 추천과 `지도 ↗` · 합격 · 불합격 메모와 `메모 수정/해제` · 지도 끌어서 이동. v3.50부터 카드 제목이 `다음 추천`·`✓ 합격`·`📌 불합격 / 메모`로 줄고 목록 줄에 `위치` 버튼이 붙습니다.*

- **① 주소 여러 줄 붙여넣기 (v3.43)** — `주소 목록 / 편집` 창에서 `+ 여러 줄 붙여넣기`를 누르고 한 줄에 한 곳씩 주소를 붙여넣습니다. `국소명 / 주소` 또는 `국소명⇥주소`(탭) 형식도 읽어 앞을 국소명, 뒤를 주소로 나눕니다. 빈 줄과 이미 있는 주소(공백·대소문자 무시)는 거르고, `클립보드 붙여넣기`로 바로 붙일 수 있습니다. `감지 N곳`으로 줄 수를 보여 주고 `끝에 추가`를 누르면 안드로이드 `Geocoder`로 좌표를 바꿔(진행률 `좌표 변환 중 2 / 5`) 핀으로 저장합니다. 좌표를 못 찾은 줄은 `좌표 변환 실패 N건: …`으로 알려 줍니다.
- **② 주소 목록 / 편집 (v3.44)** — 고정 번호(1, 2, 3…) 순서로 저장된 주소를 보여 줍니다. 줄마다 **`↑`·`↓`** 순서 이동, **`삭제`**, **`+ 바로 아래에 추가`**(그 번호 바로 다음 자리에 끼워 넣고 1부터 번호를 다시 매김)가 있고, 위의 **`번호 다시 매기기`** 로 빈 번호를 1~N번으로 정리합니다. 삭제만 하면 남은 번호는 그대로이고, 창 아래 `초기화`(v3.47에서 이 창으로 옮김)에서 `전체 삭제` 또는 `합격만 초기화`를 고릅니다.
- **③ `진행 N` · `합격 N` · `불합격 N` 토글 (v3.47·v3.48·v3.50)** — 탭 맨 위 컨트롤 카드에 있는 세 토글입니다(기본 모두 ON, 누른 상태는 기기에 저장). 켜진 토글의 핀만 지도에 그리고 아래 목록도 그 종류만 보여 줍니다 — `진행`은 `다음 추천`, `합격`은 `✓ 합격`, `불합격`은 `📌 불합격 / 메모`. **v3.50**에서 카드 제목에서 `주소`를 줄였고, **v3.48**에서 `다음 추천` 카드 위의 중복 `불합격 N곳` 표기를 없앴습니다(위 토글과 `📌 불합격 / 메모` 카드에 이미 표시).
- **④ 핀 탭 = 합격 · 길게 = 불합격 메모 (v3.43·v3.44)** — 지도의 번호 핀이나 목록의 `✓`를 **한 번 탭하면 합격**(회색 `✓` 핀, 다시 탭하거나 `합격 취소`를 누르면 진행으로 복귀), **길게 누르면 메모 입력 창**이 열립니다. 메모를 저장하면 그 곳은 **빨간 핀**이 되고 진행·합격 목록에서 빠져 아래 `📌 불합격 / 메모` 카드에 모입니다(예: `전주 옆 통신함 잠김 · 재방문 시 열쇠 필요`). `메모 수정/해제`로 다시 진행으로 되돌릴 수 있습니다.
- **⑤ `순서 고정 ON/OFF`** — `순서 고정 OFF`(기본)면 `다음 추천`을 **내 위치에서 가까운 순**으로 정렬합니다(직선거리, `0.4 km`, GPS를 아직 못 잡으면 `위치 확인 중`). `순서 고정 ON`이면 **번호 순서대로** 추천하되, 합격 처리한 번호 다음부터 이어 보여 줍니다(예: `16번 합격 · 그다음 번호부터 추천` → 17번부터). 건너뛴 앞 번호는 그 아래에 붙습니다.
- **⑥ 지도 — 위성 | 일반 · 내 위치 · 확대(기본 15단계) · 끌어서 이동 (v3.44·v3.47)** — 지도는 `나침반/최적화`와 같은 OpenStreetMap·Esri 타일을 직접 그립니다. 오른쪽 위 `위성 | 일반` 전환, `내 위치`(현재 GPS 위치와 기본 15단계로 이동), `+`·현재 단계·`-` 버튼으로 확대 단계를 바꾸고, **두 손가락 핀치로 확대·축소**, **한 손가락 드래그로 지도를 끌어 옮깁니다**. 핀 탭·길게 누르기는 옮긴 지도 기준으로 맞습니다. **v3.48**부터 지도 영역이 테두리 안으로 잘려(`clipToBounds`) `내 위치` 글자·핀이 지도 밖으로 삐져나오지 않습니다.
- **⑦ 목록 줄의 `위치` · `지도 ↗` (v3.50)** — 목록 각 줄 오른쪽에 파란 **`위치`** 버튼과 **`지도 ↗`**가 나란히 있습니다. `위치`를 누르면 지도 중심을 그 주소 좌표로 옮기고 지도 카드 쪽으로 스크롤해 바로 보여 줍니다(그 종류 토글이 꺼져 있으면 먼저 켜고, 좌표가 없으면 안내만 남깁니다). `지도 ↗`는 짧게 누르면 지도 앱, 길게 누르면 지도 앱 선택 — 그 주소를 지도 앱에서 엽니다.
- **⑧ `메일 보내기` (v3.51)** — 컨트롤 카드 둘째 줄 오른쪽 `메일 보내기` 버튼을 누르면 `무선국 점검 현황 메일` 창이 열립니다. 별도 권한·로그인 없이 폰 메일 앱(`mailto:`)을 열어 제목 `[Field Tool] 무선국 점검 현황 (날짜)`와 요약줄, `■ 불합격 / 메모 → ■ 진행 → ■ 합격` 순서의 본문(메모 포함)을 자동으로 채워 줍니다. 받는 사람은 비워도 되고, 최근 보낸 메일 주소 최대 5개를 **`최근 ▾`** 드롭다운에서 고를 수 있습니다(같은 주소는 다시 보내면 맨 위로 이동, 각 줄 `×`로 삭제). 주소 형식이 틀리면 메일 앱을 열지 않고 안내하며, 메일 앱이 없으면 공유 시트로 대신 엽니다.
- 주소 예시는 `경기도 OO시 OO면 OO리 123`처럼 실제와 다른 가명으로 적혀 있습니다.

> `무선국` 탭은 `✎ 편집`의 `탭 순서`, `1화면 대시보드`의 `무선국 지도` 위젯, 태블릿 2분할에서도 다른 탭과 똑같이 고를 수 있습니다. 예전 다섯 탭 순서를 저장해 둔 폰에서도 덮어 설치하면 `무선국` 탭이 맨 뒤에 붙어 그 순서를 지킵니다.

---

## 10. 설치와 첫 실행

1. [최신 릴리스](https://github.com/idria1437/Field_tool/releases/latest)에서 `FieldTool_3.52.apk`를 내려받습니다.
2. 파일을 눌러 설치합니다(처음 한 번 "출처를 알 수 없는 앱" 허용이 필요할 수 있습니다).
3. 앱을 열고 **권한 허용** → **정확한 위치**와 **전화 상태**를 허용합니다.
4. 위치 권한 창에서 **정확한 위치** 스위치를 켜 주세요. "대략적 위치"만 켜면 셀 정보가 제한됩니다.
5. 플로팅 창을 쓰려면 `플로팅`을 처음 누를 때 뜨는 **다른 앱 위에 표시**를 허용합니다.
6. 앱을 닫아 둔 채 지도 위 플로팅 창에서 `PCI`·대역까지 보려면 위치를 **항상 허용**으로 두는 것이 좋습니다(그래야 안드로이드가 화면 밖 앱에 셀 목록을 가리지 않습니다).

> 버전마다 바뀐 점은 [릴리스 노트](https://github.com/idria1437/Field_tool/releases)에 정리해 두었습니다.

## 11. 권한 안내

| 권한 | 왜 필요한가 |
|---|---|
| 정확한 위치 | 안드로이드는 **위치 권한이 있어야만** 셀 정보(CellInfo)를 앱에 줍니다. 현재 위치 주소 표시에도 씁니다. |
| 전화 상태 | 신호 세기·기지국 정보 조회 |
| Wi-Fi 상태 | SSID·BSSID·주파수·링크 속도 |
| 알림(Android 13+) | 실시간 감시·모의 GPS가 켜져 있다는 알림 |
| 다른 앱 위에 표시 | 지도·갤러리 위 **플로팅 창** |
| 카메라·사진 | 워터마크 카메라, Debug Screen 캡쳐본 불러오기(사진 선택) |

- `통화테스트`(`150` 바로 발신)의 통화 권한은 그 버튼을 **처음 누를 때** 묻습니다. 거절해도 나머지 화면은 그대로 씁니다. `히든메뉴`(`319712358*`)·`디버그`(`*123456`)는 권한 없이 다이얼러에 번호를 채워 열기만 합니다.
- `무선국` 탭의 `메일 보내기`는 추가 권한이 필요 없습니다. 폰에 설치된 메일 앱을 여는 `mailto:` 방식이라 앱이 직접 메일을 보내거나 계정에 로그인하지 않습니다.
- 화면 캡쳐는 저장 공간 권한을 쓰지 않고 `MediaStore`에 저장합니다.

## 12. 기기·통신사별로 다른 부분

같은 앱이라도 모뎀과 망(SA/NSA)에 따라 보이는 값이 다릅니다.

- **5G NSA에서 `PCI`·`Band`·`NR-ARFCN`이 `-`** — 갤럭시 S25 울트라 등 일부 기기는 표준 API가 5G 셀 식별을 주지 않습니다. RSRP·SINR·RSRQ는 그대로 나옵니다.
- **5G SA에서는 `gNB-Cell`·`TAC`·`NCI`까지** 채워지는 기기도 있습니다(폴드7 등).
- **`TxPwr`·`MOD/QAM`·`MCS`·`RB`·`BLER`** 는 안드로이드 공개 API가 주지 않아 앱에 넣지 않았습니다.
- **LTE CA 중 `Band`·`BW`** — 보조 주파수 번호(B1·B7 등)를 골라내는 공개 API가 없어 `Band` 칸에는 접속한 주 밴드 하나만 나옵니다. `BW`는 **v3.43·v3.47·v3.48**부터 CA 중에도 주 셀 기준으로 고릅니다 — `PhysicalChannelConfig`에서 `EARFCN`이 같고 `CONNECTION_PRIMARY_SERVING`인 셀을 우선 고르고, 기종이 `ServiceState.cellBandwidths`만 줄 때는 CA 여부와 상관없이 목록의 첫 번째 유효 LTE 값(보통 주 셀)을 씁니다. 기기가 주 셀 `BW`를 끝까지 주지 않으면 `-`로 남습니다. 그래도 기기 OS·모뎀 펌웨어가 공개 API(`ServiceState`)에 다른 값만 보고하면 실제 대역폭과 어긋날 수 있어, **v3.49·v3.50**부터 LTE 카드 맨 아래에 값이 들어온 출처만 `BW 참고:` 줄로 보여 주며, **v3.52**부터는 `CellIdentity`·`PhysicalChannel`·`ServiceState` 풀네임과 **MHz** 단위로 적습니다(예: `BW 참고: ServiceState=[20, 10, 100] MHz`, 미지원 `UNAVAILABLE` 값은 `-`).
- **Wi-Fi의 SSID·BSSID·주파수**도 위치 권한이 있어야 채워집니다.
- 네트워크 모드를 앱에서 직접 바꾸는 것은 안드로이드가 막고 있어, `LTE/5G 전환 ↗`은 설정 화면만 열어 줍니다.

## 13. 개인정보

- 앱은 **위치를 저장하거나 외부로 보내지 않습니다.** 위치는 셀·Wi-Fi 정보 조회와 주소 표시에만 씁니다.
- `무선국` 탭에 붙여넣은 주소 목록·좌표·메모는 폰 안에만 저장합니다. 주소를 좌표로 바꿀 때만 안드로이드 `Geocoder`를 쓰고, 지도는 공개 타일(OpenStreetMap·Esri World Imagery)을 받아 그립니다.
- `무선국` 탭의 `메일 보내기`는 제목·본문·받는 사람 주소를 폰 메일 앱에 넘겨 주기만 하고 앱이 직접 메일을 보내지 않습니다. 최근 받는 사람 주소(최대 5개)도 폰 안에만 저장합니다.
- **워터마크 사진에 GPS 좌표를 넣지 않습니다.** 날짜·시간·지번주소·방위·신호만 새깁니다.
- 구글 시트는 사용자가 넣은 링크만 읽고, 시트 내용은 폰 안 캐시에만 둡니다. Apps Script PIN도 폰 안에만 저장합니다.
- 나침반 지도 좌표도 화면에 보여 주기만 하고 저장하지 않습니다.

## 14. 개발자용

```bash
# 빌드 (JDK 17, Android SDK 필요)
./gradlew assembleDebug
# 단위 테스트
./gradlew testDebugUnitTest
```

- Kotlin + Jetpack Compose, `minSdk 29`(Android 10) · `targetSdk 34`.
- 화면은 393×851dp 한 장에 스크롤 없이 들어가도록 짜여 있고, 위젯 배치는 `SharedPreferences`에 남습니다.
- 구글 시트 스크립트(`Code.gs`)는 위 [구글 시트 연동 방법](#6-구글-시트-연동-방법--읽기-전용--apps-script-웹-앱) 섹션에 접이식 코드로 실어 두었습니다. 앱 소스 코드는 저장소에 포함하지 않습니다.

---

<p align="center"><sub>Field Tool v3.52 · 현장에서 바로 쓰는 신호·주소·점검 도구</sub></p>
