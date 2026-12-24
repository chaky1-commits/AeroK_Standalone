# Aero K Aircraft Maintenance Manager — GitHub Pages PWA

## 1. GitHub Pages 배포
1. ZIP 압축을 해제합니다.
2. 압축 해제한 폴더 안의 모든 파일을 GitHub 저장소 최상위(root)에 업로드합니다.
3. GitHub 저장소의 **Settings → Pages**에서 `Deploy from a branch`를 선택하고 `main / (root)`로 저장합니다.
4. 발급된 HTTPS 주소를 PC 또는 스마트폰 Chrome에서 엽니다.
5. Android Chrome 메뉴(⋮)에서 **앱 설치** 또는 **홈 화면에 추가**를 선택합니다.

## 2. Google OAuth Client ID 설정
`config.js` 파일을 열고 아래 문자열을 보유한 Google OAuth 2.0 **웹 애플리케이션 Client ID**로 바꿉니다.

`YOUR_GOOGLE_OAUTH_CLIENT_ID.apps.googleusercontent.com`

Client ID 자체는 비밀번호가 아니지만, 승인된 JavaScript 원본에는 실제 GitHub Pages 주소를 등록해야 합니다. 예: `https://계정명.github.io` 또는 프로젝트 페이지의 실제 origin.

## 3. 기능 배치
- **DEFER / CMS:** Gmail 읽기 연결, 메일 검색 및 데이터 가져오기
- **MEL / CDL / NEF:** 항목별 첨부파일 로컬 보관
- **WORK:** Google Drive에 저장 / Drive에서 불러오기
- **OCR:** 정비보고서 이미지 문자 인식

## 4. Google Cloud 설정 — 나중에 진행 가능
웹앱의 Drive 동기화 UI와 코드가 먼저 포함되어 있습니다. 실제 Drive 사용은 Google Cloud Console 설정을 마친 뒤 가능합니다.

1. 해당 Google Cloud 프로젝트에서 **Google Drive API**를 활성화합니다.
2. OAuth 동의 화면 및 테스트 사용자/게시 상태를 설정합니다.
3. OAuth Client의 승인된 JavaScript 원본에 GitHub Pages origin을 등록합니다.
4. 실제 사이트에서 WORK → Google Drive 연결을 누르고 권한을 승인합니다.

Drive 데이터는 `appDataFolder` 영역에 `aerok-maintenance-sync.json`으로 저장됩니다. 이 영역은 앱 전용 비공개 저장공간이며 일반 Drive 파일 목록에 보이지 않을 수 있습니다. `Drive에 저장`은 현재 기기 데이터를 업로드하고, `Drive에서 불러오기`는 현재 기기의 정비 데이터와 첨부파일을 Drive 백업 내용으로 교체합니다. 불러오기 전에 현재 기기의 JSON 백업을 권장합니다.

**주의:** 한 번의 JSON 동기화 데이터는 현재 4.5MB 이하로 제한합니다. 첨부파일이 많거나 큰 경우 동기화가 실패할 수 있습니다. Drive 동기화는 자동 실시간 동기화가 아니라 WORK 페이지에서 사용자가 직접 실행하는 업로드/복원 방식입니다.

## 5. Gmail 데이터 가져오기
Gmail은 DEFER와 CMS에서만 표시됩니다. 페이지에서 Client ID를 저장하고 Gmail 연결을 누른 뒤 검색어를 입력해 메일 목록을 불러옵니다. 각 메일의 가져오기 버튼으로 현재 페이지(DEFER 또는 CMS)에 기록합니다. 실제 사용 전 Google Cloud Console에서 Gmail API 활성화 및 OAuth 읽기 권한 승인이 필요합니다. 이 기능은 메일 발송 기능이 아닙니다.

## 6. 데이터와 제한 사항
- 브라우저 로컬 저장소와 IndexedDB에 먼저 저장됩니다. PC와 스마트폰의 로컬 데이터는 자동으로 합쳐지지 않습니다.
- Drive의 `Drive에 저장`은 백업 파일을 갱신합니다. 다른 기기의 변경사항을 가져오려면 `Drive에서 불러오기`를 직접 실행하세요. 동시 편집/자동 충돌 병합은 지원하지 않습니다.
- Google Cloud 설정 전에는 Gmail 및 Drive의 실제 API 호출이 정상 완료되지 않습니다.
- OCR 엔진은 CDN에서 내려받으므로 인터넷 연결이 필요합니다.
- 초기 샘플 정비기록은 데모 데이터입니다. 실제 정비 판단에 사용하지 말고 승인된 정비자료와 대조하세요.
- 이 프로젝트는 GitHub Pages에서 실행하는 PWA이며 APK가 아닙니다.
