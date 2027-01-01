# 🎯 이은경 선생님 · 중국어·한자 수업 포트폴리오 허브 (`/portfolio/`)

**라이브:** https://lek3701-dotcom.github.io/portfolio/
**용도:** 고양 등대글로벌스쿨 중국어 교사 면접용 포트폴리오 허브 (QR 카드로도 공유)

기존 `lek3701-dotcom.github.io` 저장소에는 **`portfolio/` 폴더만** 추가했다. 루트 `/`, `/all/`, `/hanja/`, `/8-7/`, `/5/`, `/7-2/`, `/8/`, `/chinese-tone-game/`, `/chinese-pronunciation-quiz/`, `/chinese-junior-100/` 는 손대지 않았고, 배포 후 모두 HTTP 200 을 확인했다.

## 구성 파일 (배포되는 것)

| 파일 | 내용 |
|---|---|
| `index.html` | 허브 페이지 (외부 의존성 0 · 자체 완결 HTML/CSS/JS) |
| `avatar.jpg` | 선생님 동그란 배지 480×480 (흰 카드 배경에 맞춘 JPEG q94) |
| `qr.png` | 허브 QR 492×492 (ECC Q · 33모듈 · box 12px · 조용한 여백 4모듈) — 페이지 하단 QR 섹션용 |
| `og-image.png` | OG/Twitter 카드 1200×630 |
| `favicon.svg` | 4색 사각 2×2 포트폴리오 그리드 + 네이비 테두리 |

그 밖에 작업 폴더에만 있는 것: `tools/build_assets.py`(자산 빌더), `tools/verify_qr.py`(QR 디코드 검증), `test_e2e.py`(Playwright E2E), `preview/`·`preview_live/`(스크린샷·리포트).

## 페이지 구성

- **상단 프로필 카드** — `avatar.jpg`, `은경샘 주니어 중국어 · @yinjing3701`, **이은경 선생님**, 한 줄 소개 *“듣고, 말하고, 직접 써 보는 살아 있는 중국어·한자 수업을 만듭니다.”*, 검증된 태그 3개만: `북경제2외대 대외한어과` · `이화여대 국제중국어교육학과` · `Instagram @yinjing3701`(→ https://www.instagram.com/yinjing3701/ )
- **핵심 웹 앱 4종 카드** (모두 새 탭 + `rel="noopener"`)
  1. 🎧 발음·성조 듣기 퀴즈 — https://lek3701-dotcom.github.io/chinese-pronunciation-quiz/ — *한국인이 헷갈리는 6가지 발음 · 53문제 · 원어민 음성 & 0.75× 느리게*
  2. 🗣️ 중등 필수 회화 100문장 — https://lek3701-dotcom.github.io/chinese-junior-100/ — *10개 주제 100문장 플래시카드 · 암기 모드 · 뜻 확인 퀴즈*
  3. 🎵 성조 리듬 챌린지 — https://lek3701-dotcom.github.io/chinese-tone-game/ — *귀와 손으로 익히는 중국어 4성 리듬 게임*
  4. ✍️ 차곡차곡 한자 학습관 — https://lek3701-dotcom.github.io/ — *한국어문회 공식 훈음 8급~3급 · 1,817자 학습관*
  - 서브 링크: 전체 급수 학습관 보기 — https://lek3701-dotcom.github.io/all/
- **하단 QR 공유 섹션** — `qr.png`, 제목 「휴대폰 카메라로 바로 열기」, 페이지 URL(`https://lek3701-dotcom.github.io/portfolio/`), 「링크 복사」 버튼(클립보드 + `execCommand` 폴백)
- OG/Twitter 메타(og:image 1200×630, twitter:card summary_large_image), canonical, theme-color `#FBF8F1`, SVG 파비콘

## 디자인 — 따뜻한 아이보리 노트

`chinese-junior-100` · `chinese-pronunciation-quiz` 와 같은 토큰을 그대로 잇는다.
`#FBF8F1` 배경 + 같은 종이 그레인, `#FFFFFF` 카드, `#1F242B` 먹색, `#3D444E`/`#5A626E` 보조 글자, `#DFD5C3` 선, 포인트 4색 — 버건디 `#B83B3A` · 오커 `#B57816` · 딥 틸 `#1E6B5C` · 네이비 `#1E3A5F` (앱 01→04 카드가 이 4색을 차례로 쓴다).
프로필 카드 위 4색 리본, 카드 왼쪽 액센트 바·번호 타일, 하단 QR 타일까지 같은 재질. 모바일 390×844 / 데스크톱 1280×900 모두 가로 오버플로 0.

## 선생님 배지 (`avatar.jpg`, QR 카드·OG의 배지)

- 원본: `work/buy-sell-real-clips/src_frames/f_014.png` (t=0.47s, 720×1280) — EP.07 썸네일 `build_badge_big.py` 와 **같은 540×540 크롭 (106,318)-(646,858)**
- 보정: `work/buy-sell-real-clips/prep_cards.py` 의 `grade_video_frame` 과 동일 (웜 화이트밸런스 R×1.020/G×1.003/B×0.970, 감마 0.95, 그림자 리프트 0.012, S커브 5%, 채도 ×1.03)
- 테두리: 아이보리 마테 `rgb(248,243,234)` + 네이비 테두리 `rgb(45,72,106)` + 옅은 그림자 (4× 슈퍼샘플링 안티앨리어싱)
- `avatar.jpg`: 480×480, 사진 원 지름 368px · 마테 10px · 네이비 7px, 흰 배경(#FFFFFF)에 합성 → 흰 프로필 카드에 이음매 없음

## QR 카드 (명함·이력서 첨부용)

- **`downloads/포트폴리오_QR카드_이은경샘.png`** — 1200×1500 RGB PNG (1,030,760 bytes)
- 위에서부터: 알약 「은경샘 주니어 중국어 · @yinjing3701」 → 선생님 배지(사진 Ø176) → 4색 성조 바 → **이은경 선생님**(Gaegu Bold) → **중국어 수업 포트폴리오** → 한 줄 소개 → QR 흰 타일(615×615 QR + 24px 여백, 타일 (268,660)-(931,1323)) → `lek3701-dotcom.github.io/portfolio` → `@yinjing3701 · 인스타그램`
- QR: `https://lek3701-dotcom.github.io/portfolio/` · ECC **Q** · 버전 4(33×33 모듈) · 모듈 15px · 조용한 여백 4모듈 · 모듈색 `#1F242B` / 흰 바탕

### QR 디코드 검증 (`tools/verify_qr.py`, OpenCV `QRCodeDetector`)

**9/9 PASS** — 모두 정확히 `https://lek3701-dotcom.github.io/portfolio/` 로 디코드:

| 검사 | 결과 |
|---|---|
| QR 카드 전체 1200×1500 | PASS |
| QR 카드 50% (600×750) | PASS |
| QR 카드 33% (396×495) | PASS |
| QR 카드 700px 폭 (약 300dpi 6cm 인쇄 상당) | PASS |
| QR 타일만 잘라서 | PASS |
| `qr.png` 원본 492px | PASS |
| `qr.png` 132px 표시 크기 | PASS |
| `qr.png` 96px | PASS |
| QR 카드 JPEG q60 재압축 | PASS |

## E2E 검수 (Playwright, `test_e2e.py` — 로컬·라이브 같은 148개 체크)

| 대상 | 결과 | 산출물 |
|---|---|---|
| 로컬 `http://127.0.0.1:8765/` | **148/148 PASS** | `preview/preview_home.png`(390×844) · `preview_desktop.png`(1280×900) · `*_full.png` · `e2e_report.json` |
| 라이브 `https://lek3701-dotcom.github.io/portfolio/` | **148/148 PASS** | `preview_live/preview_home.png` · `preview_desktop.png` · `*_full.png` · `e2e_report.json` |

체크 항목: HTTP 200 · viewport · title·lang·theme-color·OG/Twitter/canonical/favicon 메타 · h1·eyebrow·소개 문구·태그 3개·Instagram 링크(href/새 탭) · 카드 4개 각각의 href·target·rel·제목·설명·표시 주소·클릭 가림 없음 · `/all/` 서브링크 · QR 이미지 표시(naturalWidth 492)와 URL 문구 · 링크 복사 버튼(클릭→피드백→클립보드 값→원복) · 모든 `<img>` 로드 · avatar/qr 200 · 실패 요청 0 · 4xx/5xx 0 · 콘솔 error 0 · pageerror 0 · 가로 오버플로 0 (문서 + 개별 요소) · 외부 링크 GET 200 (앱 4종·Instagram·/all/·og-image·favicon).

> 이 환경의 Chromium 은 `/workspace/.cache/chromium-libs/root/usr/lib/x86_64-linux-gnu` 를 `LD_LIBRARY_PATH` 에 넣어야 뜬다(`test_e2e.py` 가 자동으로 넣는다).

## 배포

- 저장소: `lek3701-dotcom/lek3701-dotcom.github.io` (branch `main`)
- 커밋 `5e3f784` *면접용 포트폴리오 허브 추가 (/portfolio/)* — `portfolio/` 5개 파일만 추가 (440 insertions). 기존 폴더 변경 0.
- 푸시 후 라이브 확인: `/portfolio/` · `avatar.jpg` · `qr.png` · `og-image.png` · `favicon.svg` 모두 **HTTP 200**, 라이브 `qr.png` md5 `097aeeafafdcaa860005bef26cb04732` = 로컬과 동일.

## 재현

```bash
python3 work/portfolio/tools/build_assets.py all     # avatar.jpg·qr.png·favicon.svg·QR카드·og-image
python3 work/portfolio/tools/verify_qr.py            # QR 디코드 9/9
# 로컬 E2E
(cd work/portfolio && python3 -m http.server 8765 --bind 127.0.0.1 &) && sleep 1
BASE=http://127.0.0.1:8765/ OUT=$PWD/work/portfolio/preview python3 work/portfolio/test_e2e.py
# 라이브 E2E
BASE=https://lek3701-dotcom.github.io/portfolio/ OUT=$PWD/work/portfolio/preview_live python3 work/portfolio/test_e2e.py
```
