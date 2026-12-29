# geo-rebuild — AEO·GEO 최적화 제작 요청

- 라이브: https://apoco211.github.io/geo-rebuild/ — 주소 입력 → `⏳ 작업 중…` → `✅ 작업 완료` 새 주소 (3상태, 최근 접수는 localStorage 유지)
- Google Sheet 「GEO-최적화-제작-큐」: `1Q2Xp9EuyhSJ_KoaPU7dn-ihYz4v0rtSB1oyzqWFcK-M` — 헤더 `id | created_at | source_url | status | result_url | note | updated_at`
- Apps Script `geo-rebuild-queue` `/exec`: `POST {source_url, consent:true, consent_at:<ISO>}` 접수(ID `GMMDD-HHMM-SS`, status `작업 중`) · `GET ?id=` 상태 조회 · `GET ?latest=1` 최근 행
  - 의뢰자 동의: URL 입력칸 아래 필수 체크박스(미체크 시 제출 버튼 비활성) + 법적 고지·비공개 미리보기(noindex) 안내. 백엔드 v4는 모르는 필드(`consent`·`consent_at`)를 무시하므로 기존 동작 그대로 호환.
- 운영: 시트에서 `status`를 `완료`, `result_url`에 새 주소를 넣으면 앱이 15초 자동 조회(또는 `상태 새로고침`)로 완료 화면으로 바뀜
