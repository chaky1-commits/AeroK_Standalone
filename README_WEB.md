# Aero K Aircraft Maintenance Manager

이 프로젝트는 PC와 스마트폰 브라우저에서 사용하는 반응형 웹앱(PWA)입니다. GitHub Pages에 배포한 HTTPS 주소로 접속하세요. `index.html`을 휴대폰에서 직접 열면 일부 기능과 화면 표시가 정상 작동하지 않을 수 있습니다.

## 주요 메뉴
- HOME: 대시보드 및 JSON 백업/가져오기
- MEL: MEL Entries / MEL Item / CDL / NEF 자료 및 해당 분류 첨부파일
- DEFER: DEFER 기록 및 Gmail 데이터 가져오기
- CMS: CMS 기록 및 Gmail 데이터 가져오기
- WORK: ATA 순서별 정비작업 및 Google Drive 클라우드 백업/복원
- OCR: 정비보고서 이미지 문자 인식

## 배포 및 Google 설정
자세한 GitHub Pages 배포, PWA 설치, OAuth Client ID, Gmail API 및 Google Drive API 설정은 `README_GITHUB_PAGES.md`를 확인하세요.

## 데이터 주의
브라우저 데이터는 기기별로 저장됩니다. PC와 스마트폰 간 데이터 공유는 WORK 페이지의 Google Drive 기능을 사용자가 직접 실행해야 합니다. 현재 자동 실시간 동기화 및 동시 편집 충돌 병합은 제공하지 않습니다. Drive 백업 파일은 4.5MB 이하로 제한됩니다.

초기 샘플 기록은 데모 데이터이며 실제 항공기 정비 판단에 사용하지 마세요. 모든 정비 정보는 승인된 운영자 문서와 대조해야 합니다.
