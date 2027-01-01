# 🎧 은경샘 주니어 중국어 — 발음·성조 듣기 퀴즈

**라이브:** https://lek3701-dotcom.github.io/chinese-pronunciation-quiz/

원어민(Sulafat) 목소리를 듣고 헷갈리는 중국어 소리를 구별하는 듣기 퀴즈 웹 앱입니다.
중학생(주니어) 수업과 등대글로벌스쿨 중국어 교사 면접 포트폴리오용으로, `@yinjing3701`의
기존 릴스 6편(성조 탐정 · 무기음/유기음 · 권설음 · u/ü · 설면음 j·q·x · 비음 -n/-ng)과
`买/卖` 퀴즈의 검증된 원어민 오디오를 그대로 이어받았습니다.

![미리보기](og-image.png)

## 구성 — 6개 주제 · 53문제

| # | 주제 | 문제 | 핵심 대조 |
|---|---|---|---|
| 01 | 성조 탐정 | 8 | 睡觉·水饺, 买·卖, 妈·马, 我想买, 这个卖吗 |
| 02 | 무기음 vs 유기음 | 8 | 波·坡, 搭·他, 哥·科, 爸爸·怕 |
| 03 | 권설음 vs 설첨전음 | 10 | 知·资, 吃·雌, 诗·思, 十·四, 十四·四十 |
| 04 | u vs ü | 8 | 路·绿, 乌·鱼, 五·雨, 不·出·去 |
| 05 | 설면음 j·q·x | 11 | 鸡·七·西, 家·姐, 谢谢, 今·亲·新, 小·笑·叫, 钱·见·线 |
| 06 | 비음 받침 -n vs -ng | 8 | 问·忘, 心·星, 船·床, 分·风 |

- **오디오 53클립**: 기존 프로젝트에서 검증해 재사용한 39클립 + `speech --voice Sulafat`으로 새로 만들어
  F0 성조 곡선·공명(formant)·ASR로 고른 14클립(妈·马·五·雨·姐·今·亲·新·小·钱·船·床·分·风).
- 각 클립은 정상 속도 `audio/<id>.mp3` 와 **0.75× 느리게** `audio/<id>_slow.mp3`(atempo 0.75, 피치 유지) 두 벌.
- 클립별 출처·트림·길이·F0·ASR 검증: [`verify_audio.txt`](verify_audio.txt), [`clips_report.json`](clips_report.json)

## 기능

- **홈**: 주제 카드 6개(주제별 문제 수·최고 기록), **전체 랜덤 10문제 도전**(6개 주제에서 골고루),
  `성조 리듬 챌린지`(`../chinese-tone-game/`) 바로가기, **힌트(병음·뜻) 켜기/끄기** 스위치.
- **퀴즈**: 소리 듣기(다시 듣기 무제한) · **0.75× 천천히 듣기 토글** · 2지선다/3지선다 큰 터치 카드
  (힌트를 끄면 병음·뜻 스포일러 숨김, 퀴즈 화면 💡 버튼으로도 전환) · 진행 바 · 점수 · **연속 정답 스트릭**.
- **정답 확인 직후**: 한자 + 병음 + 뜻, **성조 곡선 SVG**(음절별 5도 곡선, 3성+3성 변조 등 실제 발음 반영),
  한 줄 발음 팁, 정답 소리 다시 듣기(보통/0.75×).
- **결과**: 점수(문제당 10점)·정확도·맞힌 문제·최고 연속, 등급·별·한 줄 피드백,
  **틀린 문제 다시 듣기**(보통/0.75×), **틀린 문제만 다시 풀기**, 같은 주제/랜덤 다시 도전, 다른 주제 선택.
- 모바일 390×844·PC 반응형, 상대 경로 MP3, iOS/Android 터치 오디오 언락(첫 탭에서 AudioContext resume + play 호출),
  `prefers-reduced-motion` 대응, `localStorage`에 힌트 설정·주제별 최고 기록 저장.
- 메타: `<title>`, description, Open Graph/Twitter 카드(`og-image.png` 1200×630), SVG 파비콘.

## 파일

```
chinese-pronunciation-quiz/
  index.html          앱 본체 (CSS·JS·문항 데이터 포함, 외부 의존성 없음)
  audio/              <id>.mp3 × 53 + <id>_slow.mp3 × 53
  og-image.png        링크 공유 미리보기 (1200×630)
  README.md
  verify_audio.txt    클립 53개 존재·길이·레벨·ASR 검증 로그
  clips_report.json   클립별 출처/트림/F0 요약
  tools/              gen_takes.py · analyze_new.py · build_clips.py · make_og.py · f0lib.py
  takes/              신규 Sulafat 테이크 원본 (검증 기록용)
  preview/            E2E 스크린샷 (preview_home.png · preview_quiz.png · preview_result.png …)
  test_e2e.py         Playwright E2E 검수 (99 checks)
```

## 재현

```bash
cd work/chinese-pronunciation-quiz
python3 tools/build_clips.py            # 검증된 소스 → audio/*.mp3 + *_slow.mp3 + clips_report.json
python3 tools/make_og.py                # og-image.png
# 로컬 서버 + E2E (모바일 390x844 · 데스크톱 1280x900)
python3 -m http.server 8765 --bind 127.0.0.1 &
BASE=http://127.0.0.1:8765/ OUT=$PWD/preview python3 test_e2e.py
# 라이브 검수
BASE=https://lek3701-dotcom.github.io/chinese-pronunciation-quiz/ OUT=$PWD/preview_live python3 test_e2e.py
```

## 검수 결과 (2027-01-01)

- 로컬 E2E **99/99 통과**, 라이브 E2E **99/99 통과** — 콘솔 에러 0, 4xx/5xx 응답 0, 모든 주제(8·8·10·8·11·8문제) 완주.
- 오답/정답 분기, 스트릭·점수·진행 바, 0.75× 전환(요청 파일 `_slow.mp3` 확인), 힌트 토글,
  틀린 문제 다시 풀기(2문제 100%), 랜덤 10문제(100점), 최고 기록 저장 확인.
- 오디오 53클립(+slow) 존재·디코드·RMS 0.085–0.13·길이비 1.333 확인 (`verify_audio.txt`).
