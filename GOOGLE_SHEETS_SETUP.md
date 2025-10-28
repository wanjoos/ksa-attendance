# Google Sheets API 연동 가이드

출석 데이터를 Google 스프레드시트에 자동으로 저장하는 방법입니다.

## 🚀 빠른 시작 (추천)

### 방법 1: Google Apps Script 사용 (가장 간단)

1. **Google 스프레드시트 생성**
   - Google Drive에서 새 스프레드시트 생성
   - 이름: "전체모임 출석체크"

2. **시트 설정**
   - 첫 번째 시트 이름: "출석데이터"
   - 첫 행에 헤더 입력:
     ```
     제출시간 | 학년 | 반 | 담임 | 학생이름 | 학번 | 출석상태 | 결석사유
     ```

3. **Apps Script 설정**
   - 스프레드시트에서 `확장 프로그램` → `Apps Script` 클릭
   - 다음 코드를 복사하여 붙여넣기:

```javascript
function doPost(e) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('출석데이터');
    const data = JSON.parse(e.postData.contents);
    
    // 각 학생 데이터를 한 행씩 추가
    data.students.forEach(student => {
      const timestamp = new Date(data.timestamp);
      const displayClass = data.class === 12 ? `RAA${data.grade}` : `${data.class}반`;
      
      sheet.appendRow([
        timestamp,
        data.grade + '학년',
        displayClass,
        data.teacher,
        student.name,
        student.id,
        student.status === 'present' ? '출석' : student.status === 'absent' ? '결석' : '미체크',
        student.reason || '-'
      ]);
    });
    
    return ContentService.createTextOutput(JSON.stringify({
      success: true,
      message: '출석 데이터가 저장되었습니다.'
    })).setMimeType(ContentService.MimeType.JSON);
    
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({
      success: false,
      error: error.toString()
    })).setMimeType(ContentService.MimeType.JSON);
  }
}
```

4. **배포**
   - `배포` → `새 배포` 클릭
   - 유형: `웹 앱`
   - 실행 계정: `나`
   - 액세스 권한: `모든 사용자` (학교 내부만 접근하려면 "조직 내 사용자"로 설정)
   - `배포` 클릭
   - **웹 앱 URL 복사** (예: `https://script.google.com/macros/s/AKfy...`)

5. **앱에 URL 연결**
   - `js/app.js` 파일을 열어 아래 함수를 수정:

```javascript
// Google Sheets 저장 함수
async function saveToGoogleSheets(data) {
    const SCRIPT_URL = '여기에_복사한_웹앱_URL_붙여넣기';
    
    try {
        const response = await fetch(SCRIPT_URL, {
            method: 'POST',
            mode: 'no-cors',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(data)
        });
        
        return Promise.resolve();
    } catch (error) {
        console.error('Google Sheets 저장 오류:', error);
        return Promise.reject(error);
    }
}
```

---

## 📊 방법 2: Google Sheets API v4 사용 (고급)

더 세밀한 제어가 필요한 경우 Google Sheets API v4를 직접 사용할 수 있습니다.

### 설정 단계

1. **Google Cloud Console에서 프로젝트 생성**
   - https://console.cloud.google.com 접속
   - 새 프로젝트 생성

2. **Google Sheets API 활성화**
   - API 및 서비스 → 라이브러리
   - "Google Sheets API" 검색 후 활성화

3. **API 키 생성**
   - API 및 서비스 → 사용자 인증 정보
   - 사용자 인증 정보 만들기 → API 키

4. **OAuth 2.0 클라이언트 ID 생성**
   - 사용자 인증 정보 만들기 → OAuth 2.0 클라이언트 ID
   - 애플리케이션 유형: 웹 애플리케이션
   - 승인된 JavaScript 원본: 앱이 배포될 URL

5. **코드 구현**
   - 아래 코드를 `js/google-sheets-api.js`로 저장

```javascript
// Google Sheets API 설정
const GOOGLE_API_KEY = '여기에_API_키_입력';
const GOOGLE_CLIENT_ID = '여기에_클라이언트_ID_입력';
const SPREADSHEET_ID = '여기에_스프레드시트_ID_입력';
const SCOPES = 'https://www.googleapis.com/auth/spreadsheets';

let tokenClient;
let gapiInited = false;
let gisInited = false;

// Google API 초기화
function gapiLoaded() {
    gapi.load('client', initializeGapiClient);
}

async function initializeGapiClient() {
    await gapi.client.init({
        apiKey: GOOGLE_API_KEY,
        discoveryDocs: ['https://sheets.googleapis.com/$discovery/rest?version=v4'],
    });
    gapiInited = true;
}

function gisLoaded() {
    tokenClient = google.accounts.oauth2.initTokenClient({
        client_id: GOOGLE_CLIENT_ID,
        scope: SCOPES,
        callback: '',
    });
    gisInited = true;
}

// 출석 데이터를 Google Sheets에 저장
async function saveToGoogleSheets(data) {
    if (!gapiInited || !gisInited) {
        return Promise.reject('Google API가 초기화되지 않았습니다.');
    }

    return new Promise((resolve, reject) => {
        tokenClient.callback = async (resp) => {
            if (resp.error !== undefined) {
                reject(resp);
            }
            
            try {
                const values = data.students.map(student => [
                    data.timestamp,
                    `${data.grade}학년`,
                    data.class === 12 ? `RAA${data.grade}` : `${data.class}반`,
                    data.teacher,
                    student.name,
                    student.id,
                    student.status === 'present' ? '출석' : student.status === 'absent' ? '결석' : '미체크',
                    student.reason || '-'
                ]);

                const response = await gapi.client.sheets.spreadsheets.values.append({
                    spreadsheetId: SPREADSHEET_ID,
                    range: '출석데이터!A:H',
                    valueInputOption: 'USER_ENTERED',
                    resource: { values }
                });

                resolve(response);
            } catch (error) {
                reject(error);
            }
        };

        if (gapi.client.getToken() === null) {
            tokenClient.requestAccessToken({ prompt: 'consent' });
        } else {
            tokenClient.requestAccessToken({ prompt: '' });
        }
    });
}
```

6. **HTML에 라이브러리 추가**
   - `index.html`의 `<head>` 섹션에 추가:

```html
<script async defer src="https://apis.google.com/js/api.js" onload="gapiLoaded()"></script>
<script async defer src="https://accounts.google.com/gsi/client" onload="gisLoaded()"></script>
<script src="js/google-sheets-api.js"></script>
```

---

## 🧪 테스트

1. 앱에서 학년/반 선택
2. 출석 체크
3. "출석 제출하기" 버튼 클릭
4. Google 스프레드시트에서 데이터 확인

---

## 🔧 문제 해결

### CORS 오류 발생 시
- Apps Script 방법을 사용하면 CORS 문제 없음
- API v4 사용 시 배포된 URL에서만 정상 작동

### 데이터가 저장되지 않을 때
- 브라우저 콘솔(F12)에서 오류 메시지 확인
- Apps Script 로그 확인: `실행` → `실행 로그`

### 권한 오류
- Google Drive에서 스프레드시트 공유 설정 확인
- Apps Script 배포 시 액세스 권한 확인

---

## 💡 추천 사항

**학교 행사용으로는 방법 1 (Apps Script) 추천**
- 설정이 간단함
- CORS 문제 없음
- 인증 절차 불필요
- 안정적

**장기 프로젝트는 방법 2 (API v4) 고려**
- 더 많은 기능
- 실시간 동기화 가능
- 세밀한 권한 제어

---

## 📝 참고 자료

- [Google Apps Script 문서](https://developers.google.com/apps-script)
- [Google Sheets API 문서](https://developers.google.com/sheets/api)
- [OAuth 2.0 가이드](https://developers.google.com/identity/protocols/oauth2)
