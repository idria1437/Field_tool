# 🛠️ Field Tool

<p align="center">
  <a href="https://github.com/idria1437/Field_tool/releases/latest">
    <img alt="최신 APK 내려받기" src="https://img.shields.io/badge/APK_v3.94-내려받기-2ea44f?style=for-the-badge&logo=android&logoColor=white">
  </a>
  <img alt="Android 10 이상" src="https://img.shields.io/badge/Android-10_이상-3ddc84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="버전" src="https://img.shields.io/badge/version-v3.94-4fe3e8?style=for-the-badge">
</p>

**LTE·5G 기지국 신호와 Wi-Fi·유선랜 정보를 1초마다 보여 주는 현장용 안드로이드 앱**입니다.
셀 정보 확인 · 주소 검색 · 나침반/기울기 · 점검요청 양식 · 무선국 방문 관리까지 한 앱에서 끝냅니다.

---

## 📥 설치하기

1. [**최신 APK (`FieldTool_3.94.apk`)**](https://github.com/idria1437/Field_tool/releases/latest)를 내려받아 설치합니다.
2. **출처를 알 수 없는 앱 허용** → **Google Play 프로텍트 `검사`** (차단 창이면 `세부정보 더보기` → `무시하고 설치`).
3. 앱 실행 후 **정확한 위치 · 전화 상태** 권한을 허용하면 바로 측정됩니다.

> 서명이 같아 새 버전은 기존 앱을 지우지 않고 **덮어 설치**하면 됩니다. 버전별 변경 이력은 [릴리스 노트](https://github.com/idria1437/Field_tool/releases)에서 볼 수 있습니다.

---

## 🧭 한눈에 보는 6개 탭

| | 탭 | 핵심 기능 |
|---|---|---|
| 1 | **LTE/5G** | RSRP·SINR·RSRQ·PCI, Band·CA·SA/NSA, 인접 셀 표, 속도 측정, 현장 바로가기 |
| 2 | **WIFI/LAN** | Wi-Fi·유선랜 IP/서브넷/게이트웨이/DNS, `공유기 관리 ↗`, 핑 테스트 6회 |
| 3 | **검색** | 구글 시트 주소 검색(기본 체험 시트 230곳 포함), 지도 바로열기, 줄 추가·수정 |
| 4 | **나침반/최적화** | 지도 위 나침반, 진북·자북, 기준선 1·2·3, 기울기(`0° 기준`), 플로팅 창 |
| 5 | **불만콜** | 5G 공동망 점검요청 양식, Debug Screen OCR 자동 입력, 현장 워터마크 카메라 |
| 6 | **무선국/점검** | 여러 줄 주소 핀 지도, `대상 · 완료 · 미완료` 관리, 가까운 순 추천, 현황 메일 |

---

## 1. 대시보드 · 테마 · 설정

![상단 바와 1화면 대시보드, 설정 화면, 편집 화면](docs/guide_1_dashboard.png)

- **배터리 스트립 · 하단 바** — 상단에 `상태 · V/mA/W · %/°C · 발열 배지`, 하단에 `설정` 고정 + 최대 5개 자유 구성 버튼.
- **6탭 ↔ `1화면 대시보드`** — `편집`에서 탭 순서·위젯 크기·글씨 크기를 바꿉니다.
- **테마 · 지도 설정** — 아트 테마 6종(`하늘·노을·바다·설산·대교·비`), 위젯 테마 분리, `기본 지도 앱`(`네이버지도` · `티맵` · `매번 묻기`).

---

## 2. LTE / 5G

![LTE/5G 탭](docs/guide_2_signal.png)

- **실시간 셀 정보** — `● 실시간 / 정지 중` 토글, `RSRP ≤ -110` · `SINR ≤ -2` · `RSRQ ≤ -18` 숫자만 빨강 표시.
- **인접 셀 2열 표** — LTE는 CA 파랑 강조 + **`PCI Mod 3` 경고 배지(`M3`)**, 5G NR은 `NCI · CSI-RSRP · CSI-SINR` 및 인접 셀 표(빈 더미 행 제외).
- **초슬림 속도 측정** — 탭 맨 아래 한 줄 카드(`44dp`), `지연 / 다운 Mbps / 업 Mbps` 실시간 표시.
- **현장 바로가기** — 최대 5개 자유 구성(웹 주소 · 앱 실행 · 내장 기능 8종). 길게 눌러 편집.

---

## 3. WIFI / LAN

![WIFI/LAN 탭](docs/guide_3_wifi.png)

- **Wi-Fi · 유선랜** — `IP · 서브넷 · 게이트웨이 · DNS · BSSID · Hidden/Open`, **`RSSI ≤ -75 dBm`** 빨강 표시.
- **`설정 ↗` · `공유기 관리 ↗`** — 카드 오른쪽 끝에 정렬, 게이트웨이 주소로 공유기 관리 페이지 바로 열기.
- **핑 테스트** — 게이트웨이(자동) · DNS(자동) · 구글 대상 6회 응답·평균 지연·손실률 표시.

---

## 4. 검색 · 구글 시트 · 위젯

![검색 탭](docs/guide_4_search.png)

- **기본 체험 시트 내장** — 본인 시트 주소를 저장하지 않았을 때만 **`전국청사 230곳`**(2026-07-01 행정구역 개편 반영)이 자동 연결됩니다.
- **바로열기 · 문자 통째 공유** — 빈칸이면 현재 위치로 `지도 ↗` 열기. 메신저에서 `/applink?` 문자를 통째로 공유해도 좌표 있는 링크를 우선 추출합니다.
- **홈 화면 위젯** — `주소 바로열기` 위젯(3×1 슬림 바) · 무헤더 `바로가기` 위젯(2×2, `테두리형 / 스티커`).

<details>
<summary><b>📘 구글 시트 연동 방법</b></summary>

- **읽기 전용**: 구글 시트 `공유` → `링크가 있는 모든 사용자(뷰어)` 주소를 `시트변경`에 입력.
- **편집 가능(`+ 추가`·`수정`)**: PC 브라우저에서 시트 → `확장 프로그램` → `Apps Script` → 아래 코드 붙여넣기 → `배포` → `새 배포` → `웹 앱`(실행: `나`, 액세스: `모든 사용자`) → `/exec` 주소를 앱에 입력.
- **PIN 보호**: `EDIT_PIN` 설정 시 저장 보호, `READ_PIN_REQUIRED = true` 시 조회(`doGet`)도 같은 PIN 필요. 변경 후에는 **새 버전으로 다시 배포**.
- **FAQ (왜 OneDrive 엑셀 대신 구글 시트인가요?)**: OneDrive 링크 공유는 쓰기·회수·권한 분리가 어렵습니다. 구글 시트(`제한됨`) + Apps Script 문지기(`PIN`)가 안전하고 간편합니다.

</details>

<details>
<summary><b>🧩 Apps Script 코드 (Code.gs) 펼쳐서 복사하기</b></summary>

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

---

## 5. 나침반 / 최적화

![나침반/최적화 탭](docs/guide_5_compass.png)

- **방위 + 기울기** — 진북(편각 보정) / 자북 전환, `0° 기준` · `초기화`.
- **기준선 1·2·3** — 짧게 눌러 현재 방위 고정, 길게 눌러 다이얼·숫자 지정.
- **지도 · 플로팅** — 위성/일반 전환, 센서 정확도, 다른 앱 위 신호·나침반 **플로팅 창**.

---

## 6. 불만콜 · 워터마크 카메라

![불만콜 탭](docs/guide_6_complaint.png)

- **OCR 자동 입력** — Debug Screen 캡쳐본이나 워터마크 사진을 넣으면 `RSRP · SINR · PCI · Band`를 읽어 `[5G 공동망 점검요청]` 양식을 채웁니다.
- **워터마크 카메라** — 날짜·지번주소·방위·기울기·LTE/5G 신호와 한 줄 메모를 사진에 새깁니다(**GPS 좌표 미삽입**). `Pictures/FieldTool` 저장.

---

## 7. 태블릿 · 폴드 2분할

![2분할 화면](docs/guide_7_tablet_split.png)

- 화면 가로폭 **600dp 이상**(폴드 펼침 · 태블릿)에서 6개 탭 중 **원하는 두 탭을 좌·우 2분할**로 나란히 표시합니다.
- `설정` → **`태블릿 모드`**에서 `자동 → ON → OFF`로 언제든 바꿉니다.

---

## 8. 무선국 / 점검

![무선국/점검 탭](docs/guide_8_radio.png)

- **여러 줄 주소 핀** — `국소명 / 주소`·탭 구분 주소를 한 번에 붙여넣어 지도에 번호 핀으로 표시합니다.
- **`대상 · 완료 · 미완료` 관리** — 핀 탭 = `완료`, 길게 = `미완료` 메모(빨간 핀), 목록에서 `위치`·`지도 ↗`.
- **추천 · 메일** — `순서 고정 OFF`(가까운 순) / `ON`(번호 순), **`메일 보내기`**로 점검 현황과 메모를 폰 메일 앱에 자동 작성.

---

## ℹ️ 권한 · 기기별 참고 · 개인정보

<details>
<summary><b>권한 안내 펼쳐보기</b></summary>

| 권한 | 용도 |
|---|---|
| 정확한 위치 | 셀 정보(CellInfo)·Wi-Fi SSID/BSSID 조회, 현재 주소 표시 |
| 전화 상태 | 신호 세기·기지국 정보 조회 |
| 알림 (Android 13+) | 실시간 감시·모의 GPS 상태 알림 |
| 다른 앱 위에 표시 | 플로팅 창 |
| 카메라 · 사진 | 워터마크 카메라, OCR 캡쳐본 불러오기 |

- `150통화`는 처음 누를 때만 `CALL_PHONE`을 요청하며, `히든메뉴`·`디버그`는 다이얼러만 엽니다. `메일 보내기`는 별도 권한이 없습니다.

</details>

<details>
<summary><b>기기·통신사별 차이 펼쳐보기</b></summary>

- **5G NSA**에서 일부 기기(S25 울트라 등)는 표준 API가 `PCI·Band·NR-ARFCN`을 주지 않아 `-`로 표시됩니다.
- **`TxPwr · MOD/QAM · MCS · RB · BLER`**는 안드로이드 공개 API가 제공하지 않습니다.
- **LTE CA `Band·BW`**는 주 밴드·기기 보고값 기준이며, 네트워크 모드 직접 변경은 OS 제한으로 설정 화면만 엽니다.

</details>

<details>
<summary><b>개인정보 · 개발자 정보 펼쳐보기</b></summary>

- 위치·주소 목록·메모·워터마크(GPS 좌표 미삽입)·시트 캐시·PIN은 모두 **폰 안에만 저장**됩니다.
- Kotlin + Jetpack Compose (`minSdk 29` · `targetSdk 34`). 앱 소스 코드는 이 저장소에 포함하지 않습니다.

</details>

---

<p align="center"><sub>Field Tool v3.94 · 현장에서 바로 쓰는 신호·주소·점검 도구</sub></p>
