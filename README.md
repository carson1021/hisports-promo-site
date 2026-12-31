# 진접 하이스포츠센터 홍보 홈페이지 (단일 페이지)

> 한곳에서 배우고, 안전하게 귀가하는 **진접 하이스포츠센터(하이유소년스포츠센터)** 홍보 전용 1페이지.
> 외부 라이브러리·빌드 도구 없이 `index.html` 하나로 동작하는 정적 사이트입니다. (Google SEO·구조화 데이터·Open Graph 포함)

## 0. 운영(배포) 정보 — 2026-12-26 배포 완료

| 항목 | 주소 |
|---|---|
| **운영 주소 (Vercel Production)** | https://hisports-promo-site.vercel.app |
| GitHub 저장소 (Public) | https://github.com/carson1021/hisports-promo-site |
| Vercel 프로젝트 | carson1021 팀 / `hisports-promo-site` (GitHub `main` 브랜치에 푸시하면 자동 재배포) |
| 사이트맵 | https://hisports-promo-site.vercel.app/sitemap.xml |
| robots.txt | https://hisports-promo-site.vercel.app/robots.txt |

- `index.html`·`robots.txt`·`sitemap.xml` 안의 자리표시자 주소는 모두 위 운영 주소로 **이미 교체 완료**입니다.
- 아래 2~3번은 참고용(다른 곳에 새로 배포할 때의 절차)입니다.

## 1. 폴더 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 본체 (HTML + CSS + 최소 JS 인라인, 반응형·모바일 우선) |
| `robots.txt` | 검색 크롤링 허용 + 사이트맵 위치 |
| `sitemap.xml` | 사이트맵 (이미지 14장 포함) |
| `README.md` | 이 문서 |
| `images/hero-banner-navy.png` · `.webp` | (2026-12-31~) 히어로 우측 네이비 타이틀 배너 — 966×300, 유승재님 제공 원본(`attachments/2026-12-31/HISPORTSblogtitleNavy-8e7fba26….jpg`) 그대로. `.hero-media img`는 `aspect-ratio: 966 / 300; object-fit: contain` |
| `images/hero-banner.png` | (2026-12-27~31 사용) 이전 다크 타이틀 배너 1493×640 + `hero-banner.webp` — 현재 미사용(보관) |
| `images/haidal-trio.png` | 하이달 삼총사 (원본) + `haidal-trio.webp` |
| `images/winter-special.png` | 겨울방학 썸네일 (원본) + `winter-special.webp` |
| `images/haidal-main.jpg` | 하이달 마스코트 (원본) + `haidal-main.webp` |
| `images/taekwondal.jpg` | 태권달 — 검은 띠 태권도 마스코트, 1000×1000 정사각 흰 배경 (`슛달_태권달_A4.pdf` 내장 원화 추출) + `taekwondal.webp` |
| `images/shootdal.jpg` | 슛달 — 축구공을 든 풋살(축구) 마스코트, 1000×1000 정사각 흰 배경 (`슛달_태권달_A4.pdf` 내장 원화 추출) + `shootdal.webp` |
| `images/homerundal.jpg` | 홈런달의 타격 준비 — 1000×1000 정사각 흰 배경 (홈런달 A4 PDF 내장 원화 추출, 카드 프레임에 맞춰 정사각 재구성) + `homerundal.webp` |
| `images/logo-hi-header.png` · `logo-hi-footer.png` | (2026-12-31~) 공식 로고 투명 PNG 1200×669 — `documents/hisports-trademark/v2_final/` v2 추출본(`work/hisports-trademark/v2/src_work/alpha_clean.npy`, 로고 원본 사진 `attachments/2026-12-30/photo-16d373ad15dc45c19f005e812855ef8c.jpg`)에서 잉크만 추출 — 헤더·JSON-LD용 검은색(`#000000`) / 푸터용 흰색(`#FFFFFF`). CSS는 높이만 지정(`height: 40px; width: auto; object-fit: contain`, ≤640 34px · ≤400 32px · ≤360 28px) — 원본 종횡비 1.794 그대로 |
| `images/logo-hi-black.png` · `logo-hi-white.png` | (2026-12-27~31 사용) 이전 공식 로고(투명 배경 1440×788) — 윤곽이 뭉개져 2026-12-31 교체, 현재 미사용(보관) + 파비콘(`favicon-hi.png` 192×192·`apple-touch-icon.png` 180×180 — 네이비 라운드 사각형에 흰색 공식 로고) |
| `images/og-share-1200x630.jpg` | 카카오톡·SNS 공유 전용 이미지 — 1200×630 JPG (`og:image`·`twitter:image`) |
| `images/poster-center-promo.jpg` | 홍보 영상 1(센터 1분 소개) 포스터 — 1280×720 |
| `images/poster-baseball-promo.jpg` | 홍보 영상 2(초·중·고등 & 성인 야구 회원 모집 v2) 포스터 — 1280×720, v2 `frame_01_intro.png`에서 변환 |
| `images/poster-care-promo.jpg` | 홍보 영상 3(등록회원 전용 무료 돌봄 안내) 포스터 — 1280×720 (`documents/hisports-care-video/slides/s2_care.png`에서 변환) |
| `images/coach-ahn-heejin-portrait.jpg` · `.webp` | 안희진 태권도 코치 프로필 사진 — 600×750(4:5), 프로필 카드 오른쪽 위 웃는 사진을 크롭·2배 업스케일 (`documents/hisports-coaches/안희진_태권도_코치_프로필.png` 원본) |
| `images/coach-ahn-heejin-card.jpg` · `.webp` | 안희진 태권도 코치 프로필 카드 원본 — 800×1130, `#coaches` 「프로필 원본 보기」 라이트박스(`#coach-modal`)용 |
| `images/coach-kim-mingu-portrait.jpg` · `.webp` | 김민구 코치 프로필 사진 — 600×750(4:5), 2026-12-28 카카오톡 원본 사진(`1955×1714`)에서 크롭 (`documents/hisports-coaches/김민구_코치_프로필.png` 원본 카드와 같은 사진) |
| `images/coach-kim-mingu-card.jpg` · `.webp` | 김민구 코치 프로필 카드 최종본(시안 B · 딥네이비/군청색) — 1080×1440, `#coaches` 「프로필 원본 보기」 라이트박스(`#coach-modal`)용 (`documents/hisports-coaches/김민구_코치_프로필.png`) |
| `images/coach-cho-gaeun-portrait.jpg` · `.webp` | 조가은 보조코치 프로필 사진 — 600×750(4:5), 2026-12-28 카카오톡 원본 사진(`2048×1407`) 좌표 `(1200,260)~(2000,1260)` 크롭 (`documents/hisports-coaches/조가은_보조코치_프로필.png` 카드와 같은 사진) |
| `images/coach-cho-gaeun-card.jpg` · `.webp` | 조가은 보조코치 프로필 카드 최종본(딥네이비) — 1080×1440, `#coaches` 「프로필 원본 보기」 라이트박스(`#coach-modal`)용 (`documents/hisports-coaches/조가은_보조코치_프로필.png`) |
| `images/coach-lee-jaewon-portrait.jpg` · `.webp` | 이재원 코치 프로필 사진 — 600×750(4:5), 2026-12-29 사진 교체(모자 벗은 컷, 카카오톡 원본 `1536×2048`, `…161603894_01`) 좌표 `(690,560)~(1460,1522)` 크롭 (`documents/hisports-coaches/이재원_코치_프로필.png` 카드와 같은 사진) |
| `images/coach-lee-jaewon-card.jpg` · `.webp` | 이재원 코치 프로필 카드 최종본(딥네이비, 2026-12-29 사진 교체·`남양주 금곡고등학교 야구단` 표기 반영) — 1080×1440, `#coaches` 「프로필 원본 보기」 라이트박스(`#coach-modal`)용 (`documents/hisports-coaches/이재원_코치_프로필.png`) |
| `videos/center-promo.mp4` | 진접 하이스포츠센터 1분 소개 영상 — 1280×720 · H.264 High/yuv420p · CRF 31 · +faststart · AAC 128k · 60.77초 · 약 4.0MB |
| `videos/baseball-promo.mp4` | 초·중·고등 & 성인 야구 회원 모집 영상 v2 — 1280×720 · 30fps · H.264 High/yuv420p · CRF 31 · +faststart · AAC 128k/48kHz · 60.83초 · 약 4.2MB (원본 1080p: `documents/hisports-baseball-video-v2/`) |
| `videos/care-promo.mp4` | 등록회원 전용 무료 돌봄 안내 영상 — 1280×720 · 30fps · H.264 High/yuv420p · CRF 31 · +faststart · AAC 128k/48kHz · 57.20초 · 약 3.9MB (원본 1080p: `documents/hisports-care-video/`) |

- 페이지는 `<picture>`로 **WebP를 먼저** 불러오고, 지원하지 않는 브라우저에서는 원본 PNG/JPG로 자동 대체됩니다.
- 홍보 영상은 `#videos` 섹션(데스크톱 3열 · 1023px 이하 2열 · 900px 이하 1열, 카드 높이 동일)에서 `<video controls preload="metadata" playsinline poster="...">`로 바로 재생됩니다. 원본(1920×1080)은 `documents/hisports-promo-video/`, `documents/hisports-baseball-video-v2/`, `documents/hisports-care-video/`에 그대로 보관되어 있습니다.
- 이미지 경로는 모두 상대 경로(`images/...`)라서 어떤 호스팅(Vercel·GitHub Pages·Netlify 등)에 올려도 그대로 동작합니다.

## 2. 배포 전에 꼭 할 일 — 자리표시자(placeholder) 주소 바꾸기

`index.html`, `robots.txt`, `sitemap.xml` 안의 **`https://example.com`** 은 실제 주소가 아닌 자리표시자입니다.
배포 후 받은 실제 주소(예: `https://hisports-promo-site.vercel.app`)로 아래처럼 한 번에 바꿀 수 있습니다.

```bash
cd documents/hisports-promo-site
grep -rl --exclude=README.md 'https://example.com' . | xargs sed -i 's#https://example.com#https://<실제-주소>#g'
# 확인
grep -rn 'example.com' index.html robots.txt sitemap.xml
```

바꿔야 하는 곳:
- `index.html` — `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD 2개(`url`·`@id`·`image`)
- `robots.txt` — `Sitemap:` 줄
- `sitemap.xml` — `<loc>`와 `<image:loc>` 전체

> 실제 주소가 정해지기 전에는 이 상태로 배포해도 화면은 정상적으로 보입니다. 다만 검색엔진 정식 등록 전에 반드시 주소를 바꿔 다시 배포하세요.

## 3. Vercel 배포 (둘 중 편한 방법 하나)

### 방법 A — GitHub 저장소 + Vercel 가져오기 (수정할 때마다 자동 재배포, 추천)
```bash
cd documents/hisports-promo-site
git init
git add .
git commit -m "진접 하이스포츠센터 홍보 홈페이지"
gh repo create hisports-promo-site --public --source=. --push
```
1. https://vercel.com/new 접속 → `hisports-promo-site` 저장소 **Import**
2. Framework Preset: **Other**, Build Command·Output Directory는 비워 두기 (정적 파일 그대로 배포)
3. **Deploy** → `https://hisports-promo-site.vercel.app` 형태의 주소 발급
4. 위 2번의 `sed` 명령으로 주소를 바꾸고 `git add -A && git commit -m "실제 주소 반영" && git push` → 자동 재배포

### 방법 B — Vercel CLI로 폴더만 바로 올리기
```bash
cd documents/hisports-promo-site
npx vercel login     # 처음 한 번
npx vercel --prod    # 질문에는 기본값(Enter)으로 진행
```
배포가 끝나면 출력된 Production 주소를 복사해 2번의 `sed` 명령으로 바꾸고 다시 `npx vercel --prod` 실행.

### 방법 C — 코드 없이 드래그 & 드롭
Netlify Drop(https://app.netlify.com/drop)에 이 폴더를 통째로 끌어다 놓으면 즉시 주소가 나옵니다. (Vercel을 쓰려면 A 또는 B 권장)

## 4. Google Search Console 등록 (배포 후)

1. https://search.google.com/search-console 접속 → **속성 추가**
   - **URL 접두어** 방식 선택 → 실제 주소 입력 (예: `https://hisports-promo-site.vercel.app/`)
2. **소유권 확인** — 가장 쉬운 방법은 **HTML 태그**
   - Search Console이 주는 `<meta name="google-site-verification" ...>` 한 줄을 복사
   - `index.html`의 `<head>` 안 `<meta name="robots" ...>` 근처에 붙여넣고 다시 배포
   - Search Console에서 **확인** 클릭
   - (커스텀 도메인을 연결했다면 **도메인** 속성 + DNS TXT 레코드 방식도 가능)
3. 왼쪽 메뉴 **색인 생성 → Sitemaps** → `sitemap.xml` 입력 후 **제출**
   - 예: `https://hisports-promo-site.vercel.app/sitemap.xml`
4. 상단 검색창(**URL 검사**)에 홈 주소를 붙여넣고 **색인 생성 요청**
5. (권장) https://search.google.com/test/rich-results 에서 주소를 넣어 구조화 데이터(`SportsActivityLocation`, `FAQPage`) 오류가 없는지 확인

### 참고 — 검색 노출을 더 확실하게
- **Google 비즈니스 프로필(구글 지도)** 에 `진접 하이스포츠센터`, 주소 `경기도 남양주시 진접읍 주곡로 129`, 전화 `031-559-1133`, 영업시간 `월~금 13:00~21:00`을 등록하면 구글 검색·지도 상단에 바로 노출됩니다.
- 네이버 검색은 네이버 블로그(`https://blog.naver.com/hisportscenter`)와 네이버 플레이스가 중심입니다. 이 홈페이지는 블로그와 서로 링크로 이어져 있습니다.

## 4-1. 종목별 독립 페이지 5개 (2026-12-31 추가)

검색 유입을 위해 종목별 전용 URL·제목·설명·FAQ를 가진 정적 페이지 5개를 추가했습니다. 메인 `index.html`의 종목 카드·집중 운영 카드·푸터에서 `자세히 보기 →`로 연결되고, `sitemap.xml`에도 함께 등록됩니다.

| URL | 페이지 | 파일 |
|---|---|---|
| https://hisports-promo-site.vercel.app/programs/kids/ | 남양주 진접 유아체육 | `programs/kids/index.html` |
| https://hisports-promo-site.vercel.app/programs/jumprope/ | 남양주 진접 음악줄넘기 | `programs/jumprope/index.html` |
| https://hisports-promo-site.vercel.app/programs/taekwondo/ | 남양주 진접 태권도 | `programs/taekwondo/index.html` |
| https://hisports-promo-site.vercel.app/programs/futsal/ | 남양주 진접 풋살 | `programs/futsal/index.html` |
| https://hisports-promo-site.vercel.app/programs/baseball/ | 남양주 진접 야구 | `programs/baseball/index.html` |

- 공통 스타일: `programs/program.css` (메인과 동일한 디자인 토큰·헤더·푸터·버튼·FAQ, 종목별 포인트 컬러는 `body` 인라인 변수 `--prog`).
- 공통 요소: 공식 v2 로고(헤더 `logo-hi-header.png`·푸터 `logo-hi-footer.png`, 높이만 지정 `width: auto; object-fit: contain`), 네이비 히어로 배너(`hero-banner-navy`), 종목 5개 빠른 전환 네비게이션, 빨간 유튜브 아이콘, GA4(`GTM-5SWVWZL9`) + `contact_click` 클릭 위임 리스너, 모바일 하단 고정 CTA.
- 페이지별 JSON-LD: `Course`(provider `SportsActivityLocation`) · `FAQPage` · `BreadcrumbList` — 확인된 사실만 반영, 수강료·시간표 금액은 넣지 않고 모두 전화 상담 안내.
- 종목별 페이지의 이미지 경로는 `../../images/...`, 영상은 `../../videos/baseball-promo.mp4`(야구 페이지) 상대 경로입니다.

## 5. 페이지에 담긴 사실 정보 (검증된 내용만)

| 항목 | 내용 |
|---|---|
| 상호 | 진접 하이스포츠센터 (하이유소년스포츠센터) |
| 주소 | 경기도 남양주시 진접읍 주곡로 129 (주곡중학교 뒤편) · 우편번호 12051 |
| 좌표 (Kakao Map 지오코딩 검증) | 위도 37.726467 · 경도 127.207243 — `SportsActivityLocation` JSON-LD `geo` 및 `hasMap` 반영 |
| 전화 | 031-559-1133 |
| 문자 상담 | 010-2174-4142 (`sms:010-2174-4142`) — 밤시간·수업 중 문자 문의 환영 · `카톡 번호 복사` 버튼(번호 클립보드 복사 + 안내 토스트, 오픈카톡 링크 수신 시 교체 예정) |
| 겨울방학 특강 공지 (`#notice`) | 초등부 2027. 1. 4.~2. 26.(7주) · 유치부 2026. 12. 28.~2027. 1. 12.(11일) — 네이버 블로그 공지(2026.11.23 / 12.07 / 12.25)에서 확인한 내용만 정리 |
| 겨울방학 특강 팝업 | 첫 방문 시 화면 중앙 모달(`#notice-modal`, max-width 440px) — `자세히 보기`·`오늘 하루 보지 않기`(localStorage 당일 날짜)·`닫기(X)`·배경 클릭·ESC 닫기 |
| 운영 시간 | 평일 13:00 ~ 21:00 |
| 종목·대상 | 유아체육 · 줄넘기 · 태권도 · 풋살(축구) · 야구 / 유치·초·중·고 (유아체육·줄넘기 집중 강조) |
| 안전 셔틀 | 매회 동승자 탑승 보장 (노선·시간표는 전화 상담 안내) |
| 무료 돌봄 | 맞벌이 가정의 돌봄 걱정을 덜어 드리기 위한 **하이스포츠센터 등록회원 전용 무료 돌봄** 운영 — 세부 시간·이용 방법은 전화(031-559-1133)·문자(010-2174-4142) 상담 (`#strengths` 04 카드 · `#videos` 3번째 영상) |
| 전문 강사진 (`#coaches`) | **안희진 태권도 코치 · 김민구 코치 · 조가은 보조코치 · 이재원 코치** — 데스크톱 2×2 그리드 카드(`.coach-grid`, `repeat(2, minmax(0, 1fr))`, ≤1100px 2열, ≤700px 1열, 사진 프레임 최대 폭 420px). 안희진: 학력·자격, 수상 경력, 주요 활동 및 경력은 코치님 프로필 카드(원본 이미지)에 적힌 내용을 그대로 옮겼습니다. 김민구: 2026-12-28 확정 사실만 기재 — 담당 분야 유아체육·유아축구·유아피구·태권도 / 학력 주곡중학교·별내고등학교·동원대학교 졸업 / 자격 5종(태권도 4단·KFA 'D' License·피구 지도자 3급·피구 심판 3급·스포츠안전지도사) / 한 줄 소개. 생년월일·자격 등록번호·학과는 넣지 않았습니다. 조가은: 2026-12-28 확정 사실만 기재 — 보조코치 / 남양주 오남·광동 출신·스포츠건강과학과 / 학력 오남중학교·광동고등학교·대진대학교 스포츠건강과학과(졸업·재학 표기 없음) / 강점·역할 수업 보조·안전 관리, 아이 케어·즐거운 수업 분위기. 이재원: 2026-12-29 확정 사실만 기재 — 야구·축구 지도자 / 지도 종목 야구·축구 / 선수·지도 경력 인천 청라 리틀야구단·율곡중학교 야구부·남양주 금곡고등학교 야구단·현) 남양주 이글스 야구단 코치 / 보유 자격 축구 지도자 KFA 'D' License(사단법인 대한축구협회, 2025. 10. 13. 발급). 학력·졸업 여부 등 확인되지 않은 내용은 넣지 않았습니다. 상단에 지역 인재 고용 안내 1줄(`.coach-local`) 추가. 「프로필 원본 보기」로 각 코치의 원본 카드 이미지를 모달(`#coach-modal`)로 볼 수 있고, JSON-LD `Person`(`#coach-ahn-heejin`·`#coach-kim-mingu`·`#coach-cho-gaeun`·`#coach-lee-jaewon`) 으로 구조화했습니다. (종목별 다른 지도진 프로필은 순차 업데이트 예정 안내문 포함) |
| 연결 링크 | 네이버 블로그 `https://blog.naver.com/hisportscenter` · 유튜브 공식 채널(하이스포츠센터 · @하이스포츠센터) `https://www.youtube.com/channel/UCPuQYHgLr3Czqr_4dhdrDxw` |

**의도적으로 넣지 않은 것**: 수강료 금액·정확한 시간표·안희진·김민구·조가은·이재원 코치 외 다른 지도진 이름·이재원 코치의 학력·졸업 여부·생년월일·자격번호·학부모 후기·체험수업 여부·주차 정보 등 확인되지 않은 내용은 일절 넣지 않았습니다. 해당 문의는 모두 "전화 상담 또는 네이버 블로그 최신 공지"로 안내합니다. (겨울방학 특강 공지는 네이버 블로그 원문에 적힌 일정·내용만 반영했고, 아직 확정 전인 할인 문구는 넣지 않았습니다. 조가은 보조코치는 졸업·재학 여부와 자격증·담당 종목을 단정하지 않았습니다.)
