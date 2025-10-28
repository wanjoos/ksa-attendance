# 🚀 단일 HTML 파일 배포 가이드

## 📌 현재 구조

이 프로젝트는 여러 파일로 구성되어 있습니다:
- `index.html` - 메인 HTML
- `css/style.css` - 스타일시트
- `js/data.js` - 학급 데이터
- `js/app.js` - 앱 로직

## 🎯 단일 파일로 공유하는 방법

### 방법 1: GitHub Pages 배포 (추천 ⭐)

**가장 간단하고 프로페셔널한 방법입니다!**

1. **GitHub 계정 생성**
   - https://github.com 접속
   - 무료 계정 생성

2. **새 리포지토리 생성**
   - "New repository" 클릭
   - 이름: `ksa-attendance` (또는 원하는 이름)
   - Public 선택
   - "Create repository" 클릭

3. **파일 업로드**
   - "uploading an existing file" 클릭
   - 모든 프로젝트 파일을 드래그 앤 드롭
   - "Commit changes" 클릭

4. **GitHub Pages 활성화**
   - Settings → Pages
   - Source: "Deploy from a branch"
   - Branch: "main" 선택, 폴더: "/ (root)"
   - Save 클릭

5. **URL 확인**
   - 5분 정도 기다리면 URL 생성됨
   - `https://[your-username].github.io/ksa-attendance/`
   - **이 링크를 선생님들께 공유!**

**✅ 장점**:
- 무료
- 단일 URL로 공유
- 자동 백업
- 파일 수정 시 자동 업데이트

---

### 방법 2: Netlify 드래그 앤 드롭 (가장 빠름 ⚡)

1. **Netlify 접속**
   - https://netlify.com 접속
   - 무료 계정 생성

2. **드래그 앤 드롭**
   - 프로젝트 폴더 전체를 드래그
   - 페이지에 드롭

3. **배포 완료**
   - 즉시 URL 생성됨
   - 예: `https://random-name-123.netlify.app`
   - **이 링크를 공유!**

**✅ 장점**:
- 가장 빠름 (1분 이내)
- 파일 수정 시 재배포 간단

---

### 방법 3: 온라인 HTML 에디터 (임시 테스트용)

**빠른 테스트나 단기 사용에 적합**

1. **CodePen** (https://codepen.io)
   - New Pen 생성
   - HTML, CSS, JS를 각각 붙여넣기
   - Save → Share → Live View URL 공유

2. **JSFiddle** (https://jsfiddle.net)
   - 동일한 방식으로 코드 입력
   - Save → Share URL 공유

**⚠️ 주의**: 데이터가 저장되지 않을 수 있음

---

### 방법 4: 파일 공유 (오프라인 환경)

**인터넷 없이 사용해야 하는 경우**

1. **프로젝트 폴더 압축**
   ```
   ksa-attendance.zip
   ├── index.html
   ├── css/
   ├── js/
   └── README.md
   ```

2. **공유 방법**:
   - Google Drive에 업로드 → 링크 공유
   - USB에 복사하여 배포
   - 이메일로 전송

3. **사용 방법 안내**:
   ```
   1. 압축 파일 다운로드
   2. 압축 해제
   3. index.html 파일을 Chrome/Safari로 열기
   4. 사용!
   ```

**⚠️ 주의**: 폴더 구조를 그대로 유지해야 함

---

## 🔧 단일 HTML 파일 생성 (고급)

정말로 단일 파일이 필요한 경우, 아래 도구를 사용하세요:

### 자동 통합 도구

**온라인 도구**:
1. https://inliner.vercel.app
   - index.html 파일 업로드
   - 자동으로 CSS, JS가 인라인으로 통합됨
   - 단일 HTML 파일 다운로드

**Node.js 사용**:
```bash
# npm 설치 필요
npm install -g inliner
inliner index.html > attendance-single.html
```

---

## 📱 모바일에서 접속 방법

### URL 공유 후:

1. **QR 코드 생성** (추천 ⭐)
   - https://qr-code-generator.com 접속
   - URL 입력
   - QR 코드 생성
   - 인쇄하여 게시판에 부착
   - 선생님들이 QR 코드 스캔

2. **단축 URL 생성**
   - https://bitly.com
   - 긴 URL을 짧게 변환
   - 예: `bit.ly/ksa-attendance`

3. **카카오톡 공유**
   - URL을 복사하여 단톡방에 공유
   - 선생님들이 즐겨찾기에 추가

---

## ✅ 추천 배포 방식 (상황별)

### 📚 학교 행사 (공식)
- **GitHub Pages** 사용
- 학교 도메인 연결 가능
- 전문적인 URL

### ⚡ 긴급 테스트
- **Netlify** 사용
- 즉시 배포
- 빠른 수정

### 🏫 오프라인 환경
- **파일 공유** 사용
- USB 배포
- 인터넷 불필요

### 🧪 개발/테스트
- **로컬 파일** 사용
- 브라우저에서 직접 열기
- 빠른 개발

---

## 🎯 체육대회 당일 체크리스트

### 하루 전:
- [ ] URL 생성 및 테스트
- [ ] QR 코드 인쇄
- [ ] 단축 URL 생성
- [ ] 선생님들께 공지

### 당일 아침:
- [ ] URL 접속 테스트
- [ ] 데이터 초기화 (필요시)
- [ ] 공지 재발송

### 행사 중:
- [ ] 관리자 대시보드 모니터링
- [ ] 미제출 학급 독려

### 행사 후:
- [ ] 엑셀 다운로드
- [ ] 데이터 백업
- [ ] 결석자 명단 확인

---

## 💡 Pro Tips

1. **북마크 추가**
   - 선생님들께 즐겨찾기 추가 안내
   - 홈 화면에 추가 방법 안내

2. **테스트 계정**
   - 테스트용 데이터로 미리 연습
   - 선생님들께 데모 시연

3. **백업**
   - localStorage 데이터는 브라우저에만 저장
   - 중요한 경우 Google Sheets 연동 권장

4. **속도 최적화**
   - CDN 사용 고려
   - 이미지 압축

---

## 📞 문제 해결

### Q: URL이 작동하지 않아요
A: 
- 5-10분 기다리기 (배포 시간)
- 브라우저 캐시 삭제
- 다른 브라우저로 시도

### Q: 데이터가 사라졌어요
A:
- localStorage는 브라우저별로 저장됨
- 같은 브라우저 사용 필요
- Google Sheets 연동 권장

### Q: 모바일에서 느려요
A:
- 최신 Chrome/Safari 사용
- 백그라운드 앱 종료
- 브라우저 캐시 삭제

---

## 🎉 배포 완료 후

URL이 생성되면:
1. ✅ 선생님들께 공지
2. ✅ QR 코드 게시
3. ✅ 테스트 진행
4. ✅ 관리자 대시보드 확인

**행운을 빕니다! 🎊**
