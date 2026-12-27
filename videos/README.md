# 홍보 영상 (웹 최적화본)

| 파일 | 내용 | 규격 |
|---|---|---|
| `center-promo.mp4` | 진접 하이스포츠센터 1분 소개 영상 | 1280×720 · H.264 High(yuv420p) · CRF 31 · AAC 128kbps · 60.77초 · 약 4.0MB · +faststart |
| `baseball-promo.mp4` | 초·중·고등 & 성인 야구 회원 모집 영상 | 1280×720 · H.264 High(yuv420p) · CRF 31 · AAC 128kbps · 58.83초 · 약 4.2MB · +faststart |
| `care-promo.mp4` | 등록회원 전용 무료 돌봄 안내 영상 | 1280×720 · H.264 High(yuv420p) · CRF 31 · AAC 128kbps · 57.20초 · 약 3.9MB · +faststart |
| `story-shorts.mp4` | 30초 세로 스토리 쇼츠 v2(실제 센터 사진) — 「인사도 못 하던 아이, 몇 주 뒤 달라진 모습」 | 720×1280(9:16) · H.264 High(yuv420p) · CRF 27 · AAC 128kbps/48kHz · 32.72초 · 약 3.3MB · +faststart |

- 원본(1920×1080)은 `documents/hisports-promo-video/진접_하이스포츠센터_홍보영상_1분.mp4`, `documents/hisports-baseball-video-v2/진접_하이스포츠센터_야구_홍보영상_v2_1분.mp4`, `documents/hisports-care-video/진접_하이스포츠센터_무료돌봄_홍보영상_1분.mp4` 에 그대로 보관되어 있습니다.
- 세로 스토리 쇼츠 v2 원본(1080×1920)은 `documents/hisports-shorts-story/진접_하이스포츠센터_스토리쇼츠_30초_실제센터v2.mp4` 에 보관되어 있습니다. (v1 AI 실사 버전: `documents/hisports-shorts-story/진접_하이스포츠센터_스토리쇼츠_30초.mp4`)
- 포스터: `images/poster-center-promo.jpg`, `images/poster-baseball-promo.jpg`, `images/poster-care-promo.jpg` (각 1280×720), `images/poster-story-shorts.jpg` (720×1280)
- `index.html` 의 `#videos` 섹션에서 `preload="metadata"` 로 바로 재생됩니다. (가로 영상 3편: 데스크톱 3열 · 1023px 이하 2열 · 900px 이하 1열 / 세로 스토리 쇼츠: 9:16 하이라이트 카드로 그리드 아래 배치, PC 좌측 세로 플레이어 + 우측 스토리 요약, 900px 이하 세로 스택)
