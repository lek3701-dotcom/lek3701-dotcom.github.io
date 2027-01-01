# 🗣️ 은경샘 주니어 중국어 — 중등 필수 회화 100문장

**라이브:** https://lek3701-dotcom.github.io/chinese-junior-100/

중학생(주니어) 눈높이의 필수 중국어 회화 100문장을 **원어민 목소리(Sulafat)로 듣고, 카드를 뒤집어 병음·뜻·상황 팁까지 익히는 플래시카드 웹 앱**입니다.
등대글로벌스쿨 중국어 교사 면접 포트폴리오 및 중등 수업용 2번 웹 앱으로, `발음·성조 듣기 퀴즈`(`/chinese-pronunciation-quiz/`)·`성조 리듬 챌린지`(`/chinese-tone-game/`)와 같은 **따뜻한 아이보리 노트** 브랜드 디자인을 잇습니다.

![미리보기](og-image.png)

## 구성 — 10개 주제 × 10문장 = 100문장

| # | 주제 | 예시 문장 |
|---|---|---|
| 01 | 인사·안부 | 你好！ · 最近怎么样？ · 好久不见！ |
| 02 | 자기소개·학교생활 | 我叫智秀。 · 我最喜欢体育课。 · 我是韩国人。 |
| 03 | 교실·수업 표현 | 老师，我有问题。 · 请再说一遍。 · 我明白了。 |
| 04 | 숫자·시간·날짜 | 现在几点了？ · 今天星期几？ · 明天见！ |
| 05 | 감정·상태·리액션 | 太好了！ · 没关系。 · 加油！ |
| 06 | 취미·일상·친구 | 周末你一般做什么？ · 我们一起做作业吧。 |
| 07 | 음식·주문·카페 | 请给我这个。 · 请少放点糖。 · 我要打包。 |
| 08 | 쇼핑·가격·부탁 | 我只是看看。 · 这个可以便宜一点吗？ · 请帮帮我。 |
| 09 | 길 찾기·교통·여행 | 请问，洗手间在哪里？ · 一直往前走。 · 我迷路了。 |
| 10 | 격려·칭찬·마무리 | 你做得很好！ · 谢谢你！ · 路上小心。 |

- 모든 문장: **간체자 + 병음(성조 부호, 음절별 표기) + 한국어 뜻 + 한 줄 상황 팁**
- 병음은 **원래 성조(사전형)** 로 적고, 실제 발음에서 달라지는 **3성+3성 변조(你好 → ní hǎo), 一·不 변조(一遍 → yí biàn, 不要 → bú yào)** 는 팁에서 바로 짚어 줍니다.
- 병음 글자색 = 성조: 1성 버건디 `#B83B3A` · 2성 딥 오커 `#B57816` · 3성 딥 틸 `#1E6B5C` · 4성 딥 네이비 `#1E3A5F` · 경성 회색 `#6B7280`

## 음성 — 100문장 원어민 `Sulafat` MP3

- `speech --voice Sulafat` 로 100문장 전부 `audio/s001.mp3` ~ `audio/s100.mp3` 생성 (24kHz 모노, 총 1.5MB / 148초)
- 길이·무음(앞/뒤/내부)·클리핑·음량 검수: [`verify_audio.txt`](verify_audio.txt) — 100/100 문제 0건
- **0.75× 느리게 듣기**는 별도 파일 없이 웹 오디오 `playbackRate = 0.75`(+ `preservesPitch`)로 재생하며, 재생 중에 토글해도 즉시 반영됩니다.

## 기능

- **홈**: 전체 진행률(익힘 체크/100) 바 · 10개 주제 카드(각 `n/10 익힘` 배지 + 미니 진행 바 + 퀴즈 최고 기록) ·
  **오늘의 추천 5문장**(날짜 씨앗으로 정해지고 안 외운 문장 우선) · **⭐ 복습할 문장** 모음 ·
  `발음·성조 듣기 퀴즈` / `성조 리듬 챌린지` 바로가기 · `@yinjing3701` 헤더·성조 색 범례
- **플래시카드 학습**
  - 앞면: 큰 간체자 + **암기 모드**(`한자만` / `+ 병음` / `+ 뜻`) — 고른 모드는 저장됨
  - **탭하여 뒤집기**(3D flip): 간체자 + 성조 색 병음 + 뜻 + 💡 한 줄 팁
  - 🔊 **원어민 발음 듣기**(재생 중 표시, 다시 누르면 정지) · 🐢 **0.75× 느리게** 토글
  - ⭐ **복습 저장** · ✅ **외웠어요** — `localStorage`에 영구 저장
  - ← / → 이전·다음(첫/끝 카드에서 비활성), 데스크톱 **← → Space** 단축키, Esc로 홈
  - 주제 카드에서 바로 **📝 뜻 확인 퀴즈**로 이동
- **뜻 확인 4지선다 퀴즈**: 주제마다 10문장 중 **랜덤 8문항**, 보기 4개(같은 주제 뜻에서 뽑음) ·
  🔊 발음 듣기 · 정답/오답 즉시 표시 + 병음·뜻·팁 피드백 · 정답 소리 자동 재생 ·
  결과(점수·정확도·별 1~3개·최고 기록) · **틀린 문장만 다시 보기(🔊 재생)** · 틀린 문장만 다시 풀기 / 같은 주제 다시 풀기
  · 키보드 1~4로 답 고르기
- 모바일 390×844·PC 반응형, `prefers-reduced-motion` 대응, 외부 의존성 0(단일 `index.html`), SVG 파비콘, OG/Twitter 카드

## 파일

```
chinese-junior-100/
  index.html          앱 본체 (CSS·JS·100문장 데이터 인라인, 외부 의존성 없음)
  audio/              s001.mp3 ~ s100.mp3 (원어민 Sulafat)
  og-image.png        링크 공유 미리보기 (1200×630)
  data/sentences.json 100문장 원본 데이터 (주제·간체자·병음·뜻·팁)
  tools/              build.py · verify_data.py · gen_audio.py · verify_audio.py · make_og.py · template.html
  verify_audio.txt    MP3 100개 길이·음량·무음·클리핑 검수 로그
  preview/            로컬 E2E 스크린샷 (preview_home · preview_card · preview_quiz · preview_result …)
  preview_live/       라이브 E2E 스크린샷
  test_e2e.py         Playwright E2E 검수 (145 checks)
  README.md
```

## 재현

```bash
cd work/chinese-junior-100
python3 tools/verify_data.py      # 데이터 검수 (100문장·병음 pypinyin 대조·성조 부호)
python3 tools/gen_audio.py        # speech --voice Sulafat → audio/s001..s100.mp3 (병렬 3, 재개 가능)
python3 tools/verify_audio.py     # MP3 검수 → verify_audio.txt
python3 tools/make_og.py          # og-image.png
python3 tools/build.py            # template.html + data → index.html
# 로컬 서버(work/ 루트) + E2E
(cd work && python3 -m http.server 8765 --bind 127.0.0.1 &)
BASE=http://127.0.0.1:8765/chinese-junior-100/ OUT=$PWD/preview python3 test_e2e.py
# 라이브 검수
BASE=https://lek3701-dotcom.github.io/chinese-junior-100/ OUT=$PWD/preview_live python3 test_e2e.py
```

## 검수 결과 (2027-01-01)

- **데이터**: 100문장(10주제×10) · 중복 0 · 병음 음절-한자 1:1 대조(`pypinyin`) — 표기가 다른 33문장은 모두 중성(가벼운 음) 처리나 一/不 변조 표기 차이로 한 글자씩 확인해 의도한 표기 · 번체·오자 0 · 一/不 변조 팁 누락 0 · 성조 분포 1성 80 · 2성 56 · 3성 179 · 4성 144 · 경성 73음절
- **오디오**: 100개(`audio/s001.mp3`~`s100.mp3`, Sulafat) · 길이 0.50–3.06초(총 148.2초, 평균 1.48초) · `mean_volume` -22.4~-11.4dB · `max_volume` 최대 -1.3dB · 0dB 클리핑 0샘플 · 무음 최대(앞 0.33s·뒤 0.00s·내부 0.39s) — **문제 0건** ([`verify_audio.txt`](verify_audio.txt))
- **로컬 E2E**: **147/147 통과** — 콘솔 에러 0, 4xx/5xx 0, 실패 요청 0 (모바일 390×844 + 데스크톱 1280×900)
- **라이브 E2E** (`https://lek3701-dotcom.github.io/chinese-junior-100/`): **147/147 통과** — 같은 147개 검사 + 100개 MP3 전부 HTTP 200·`audio/mpeg`·용량(총 1.5MB) 확인, `og-image.png` 200, `../chinese-pronunciation-quiz/`·`../chinese-tone-game/` 링크 200
- 검사 범위: 홈(진행률·주제 10카드·오늘의 추천 5·복습·링크·성조 색 범례) / 카드 뒤집기·암기 모드 3단·성조 색 병음·음성(보통 1.0×, 0.75×, 재생 중 전환, 정지) / ⭐·✅ 저장과 `localStorage` 새로고침 유지 / 100문장 전수(문장·병음·팁 일치, 한자·병음이 카드 안에 들어옴) / 주제별 8문항 퀴즈(정답·오답·점수·피드백·오답 자동 재생) / 결과·틀린 문장만 다시 풀기·같은 주제 다시 풀기·최고 기록 / 키보드(← → Space, 1~4, Esc) / 데스크톱 레이아웃
- 배포: `gh-pages` 저장소 `lek3701-dotcom/lek3701-dotcom.github.io` `main` 브랜치에 `chinese-junior-100/` 폴더만 추가 — 기존 한자 학습관·`chinese-tone-game/`·`chinese-pronunciation-quiz/` 무변경
