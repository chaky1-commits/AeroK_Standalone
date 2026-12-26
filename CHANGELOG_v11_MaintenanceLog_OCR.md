# v11 – Flight & Maintenance Log OCR support

- Aero-K FLIGHT & MAINTENANCE LOG 사진에 맞춰 OCR 필드 추출을 보강했습니다.
- REGISTRATION, DATE, FLIGHT/LEG, ATA, MALFUNCTION, CORRECTIVE ACTION 외에 LOG PAGE NO., STATION, MAINTENANCE ITEM NO.를 추가했습니다.
- MEL 참조번호(예: MEL 34-11-01A)의 앞 두 자리에서 ATA를 보조 추출합니다. ATA 원문 값이 있으면 원문을 우선합니다.
- 날짜가 `25 DEC 2026` 형식으로 인식되면 `2026-12-25`로 정규화합니다.
- K로 시작하는 페이지 번호를 보조 추출합니다.
- 필기체, 편명과 해당 결함의 LEG 연결은 자동 확정하지 않으며 저장 전 원본 대조가 필요합니다.
- 실제 로그 사진은 개인정보 및 서명 정보 보호를 위해 배포 ZIP에 포함하지 않았습니다.
