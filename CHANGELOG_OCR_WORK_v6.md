# Aero K v6 — OCR to WORK 개선

## 반영 사항
- OCR 항목을 Aircraft Registration, Date, Flight No., Leg No. (1–4), From/To, ATA, OCC, Type, Malfunction (Item B), Corrective Action으로 분리했습니다.
- Flight No.는 `FLIGHT NO.` 또는 `FLIGHT NUMBER` 라벨에서 추출합니다. 일반 `FLIGHT`를 편명으로 오인하지 않도록 했습니다.
- Leg No.는 1~4 범위로 별도 저장하며, WORK 화면에서 표시합니다. 기존 `occ` 값은 별도 필드로 보존합니다.
- Malfunction 및 Corrective Action은 여러 줄 입력/수정이 가능하도록 했습니다.
- 기번, 결함, 조치 내용이 확인되지 않으면 OCR 저장을 막습니다.
- 같은 기번·날짜·편명·레그·결함 조합이 있으면 중복 가능성을 알려주고 사용자 확인을 받습니다.
- WORK의 기존 ATA 정렬, 공통 검색, Tail No. 필터, Drive 수동 백업/복원 구조는 유지했습니다.

## 사용 흐름
1. OCR 페이지에서 카카오톡 사진을 선택합니다. (기기에서 사진을 저장했거나 파일 선택이 가능한 상태여야 합니다.)
2. OCR 실행 후 자동 추출된 항목을 원본과 대조합니다.
3. 잘못 인식된 항목을 직접 수정합니다.
4. `정비기록으로 저장`을 누르면 WORK에 등록됩니다.
5. WORK 페이지에서 ATA별 기록을 확인합니다.

## 주의
- OCR은 이미지 품질과 보고서 레이아웃에 따라 오인식할 수 있으므로 검토/수정이 필수입니다.
- 이 버전은 카카오톡 공유 메뉴에서 앱으로 직접 전달하는 Share Target을 구현한 버전은 아닙니다. 현재는 OCR 페이지의 사진 선택 방식입니다.
- 기존 로컬 데이터는 브라우저 저장소에 유지됩니다. 배포 전 JSON 백업을 권장합니다.
