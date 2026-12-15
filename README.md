# 세영나벨 · NFC UID 출퇴근 기록기

안드로이드 폰(크롬)의 **Web NFC**로 직원 카드 UID를 읽어 출근·퇴근을 기록하는 현장용 웹앱입니다.
설치 없이 브라우저로 열고, 한 번 열어 두면 `홈 화면에 추가`로 앱처럼 쓸 수 있습니다.

- 주소: **https://pdy85.github.io/nfc-attendance/**
- 기록 시트: https://docs.google.com/spreadsheets/d/1SibVrFb161OvHEKxLpQbIaeYr_4XQ-6i1Jbq8Ml0y9g/edit
- 데이터는 이 기기(브라우저 localStorage)에 저장되고, 구글 시트 웹훅을 설정하면 시트에도 쌓입니다.

## 현장 사용법

1. 안드로이드 크롬에서 위 주소를 엽니다. (NFC가 켜져 있어야 합니다)
2. **홈 화면에 추가** — 메뉴 → `홈 화면에 추가`(또는 하단의 설치 버튼)로 앱처럼 실행합니다.
3. **NFC 스캔 시작** 버튼을 누릅니다. 상태 표시가 `NFC 스캔 중`으로 바뀝니다.
4. 직원이 카드를 폰 뒷면(카메라 근처)에 대면
   - 오늘 기록이 없으면 **출근**, 출근만 있으면 **퇴근**으로 자동 기록됩니다.
   - 큰 글씨 배너 + 비프음 + 진동으로 바로 알려 줍니다.
5. 처음 보는 카드는 **이름 입력창**이 떠서, 그 자리에서 등록과 동시에 기록됩니다.
6. 퇴근까지 찍힌 직원이 다시 대면 `오늘 기록 완료` 창이 떠서 **출근 추가 / 퇴근 추가**를 고를 수 있습니다.

같은 카드를 5초 안에 다시 대면 중복으로 찍히지 않습니다.

### 카드 등록(직접)

`직원·설정` → 직원의 **수정** → **카드 다시 찍기** → 카드를 대면 그 직원 카드로 등록됩니다.
UID만 직접 입력하려면 `출퇴근 찍기` → `UID 직접 입력`을 사용하세요.

## 화면 구성

| 탭 | 내용 |
|---|---|
| 출퇴근 찍기 | 실시간 시계, NFC 대기 상태, 방금 찍힌 기록 5건, 수동 기록(직원 버튼·UID 입력) |
| 기록·집계 | 월별 근무시간 요약, 직원별 근무표, 일자별 출퇴근, **엑셀용 CSV(UTF-8 BOM)** 다운로드, 기록 직접 추가/삭제 |
| 직원·설정 | 직원 추가/수정/삭제, 카드 UID 등록·초기화, 출근 기준시각(지각 판정), 효과음·진동·화면 켜둠, 구글 시트 웹훅, 백업/복원/초기화 |

## 구글 시트에 자동으로 쌓기 (선택)

1. 기록 시트를 엽니다.
2. **확장 프로그램 → Apps Script** → 아래 코드를 붙여넣고 저장합니다.
3. **배포 → 새 배포 → 웹 앱**, 실행: `나`, 액세스: `모든 사용자`로 배포합니다.
4. 나온 **웹 앱 URL**을 앱의 `직원·설정 → 구글 시트 연동 → 웹훅 URL`에 붙여넣습니다.

```javascript
var SHEET_ID = '1SibVrFb161OvHEKxLpQbIaeYr_4XQ-6i1Jbq8Ml0y9g';
var TAB = '출퇴근기록';

function doPost(e) {
  try {
    var d = JSON.parse(e.postData.contents);
    if (d.type === 'ping') return out_({ok:true, ping:true});
    var sh = SpreadsheetApp.openById(SHEET_ID).getSheetByName(TAB);
    sh.appendRow([d.date, d.name, d.uid, d.type, d.time, d.note || '']);
    return out_({ok:true});
  } catch (err) {
    return out_({ok:false, error:String(err)});
  }
}
function doGet(e) { return out_({ok:true, alive:true}); }
function out_(o) {
  return ContentService.createTextOutput(JSON.stringify(o))
    .setMimeType(ContentService.MimeType.JSON);
}
```

앱의 같은 화면에서 코드를 **복사** 버튼으로 그대로 가져갈 수 있습니다.
웹훅이 비어 있어도 기록은 기기에 저장되고 CSV로 내려받을 수 있습니다(오프라인 대기분은 나중에 자동 전송).

## 백업

기록은 브라우저 저장소에 있어서, 폰을 바꾸거나 인터넷 기록을 지우면 사라집니다.
`직원·설정 → 백업 파일 저장`으로 JSON을 받아 두고, 새 기기에서 `백업 복원`으로 불러오세요.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (HTML/CSS/JS 한 파일) |
| `manifest.webmanifest` | 홈 화면 추가(PWA) 설정 |
| `icon.svg` | 앱 아이콘 |
| `sw.js` | 오프라인 캐시(네트워크 우선) |

## 요구 사항

- NFC UID 읽기: **안드로이드 크롬 + HTTPS + NFC 켜짐**
- 아이폰 사파리는 Web NFC를 지원하지 않습니다. (수동 기록은 사용 가능)
