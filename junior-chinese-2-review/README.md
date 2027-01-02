# 📚 맛있는 주니어 중국어 2권 총복습 시험 · 웹퀴즈

**라이브:** https://lek3701-dotcom.github.io/junior-chinese-2-review/

『맛있는 주니어 중국어 2권』(엄영권 저 · JRC북스, 총 12과) 마무리 **총복습 시험 자료 2종**입니다.
중2 학생 2명과의 토요 줌 수업용으로, `은경샘 주니어 중국어`의 **따뜻한 아이보리 노트** 디자인을 잇습니다.

## 구성 (20문항 · 100점 + 보너스 스피킹 미션)

| Part | 범위 | 내용 | 문항 |
|---|---|---|---|
| Part 1 | 1~4과 | 시간·나이·날짜·요일 | 1~5번 (각 5점) |
| Part 2 | 5~8과 | 누구에게·장소·계획 (`跟…学`, `给…打电话`, `在…做什么`, `去哪儿…`) | 6~10번 (각 5점) |
| Part 3 | 9~12과 | 의지 `要`·생일 `祝你生日快乐`·희망 `想`·능력 `会` | 11~15번 (각 5점) |
| Part 4 | 1~12과 종합 | 어순 배열·문장 완성 (단어 조각 클릭) | 16~20번 (각 5점) |
| 보너스 | — | 줌 2인 역할극 “친구 생일 파티 계획하기” (A·B 4~5줄, 점수 외) | — |

- 1~15번 객관식 4지선다(①②③④), 16~20번 단어 조각 클릭 어순 배열
- 문제마다 해당 과 배지(`1과`~`12과`), Part 배지, 진행 표시(`n / 20`)
- 병음은 **원래 성조(음절별 표기)** 이며, 실제 발음에서 달라지는 부분은 해설에서 짚습니다 (`一个 → yí ge`, `不客气 → bú kè qi` 등)
- 성조 색: 1성 버건디 `#B83B3A` · 2성 딥 오커 `#B57816` · 3성 딥 틸 `#1E6B5C` · 4성 딥 네이비 `#1E3A5F` · 경성 회색 `#7A7468`

## 줌 2인 수업 기능

1. **상단 A학생 / B학생 미니 점수판** — 이름을 클릭해 바로 바꾸고(예: 학생 이름), `+1` / `−1`로 실시간 점수 기록(0 미만 불가). 이름·점수·병음 설정은 `localStorage`에 저장돼 새로고침해도 유지됩니다.
2. **병음 ON / OFF 토글** (오른쪽 위, 단축키 `P`) — 보기·대화·조각·해설·보너스 카드의 병음이 한 번에 숨/표시됩니다.
3. **정답 확인 → 즉시 해설** — 보기를 고르거나 조각을 모두 놓은 뒤 `정답 확인`(단축키 `Enter`). 정답은 ✓, 고른 오답은 ✕로 표시되고 정답 문장(한자+병음)과 간결한 한국어 해설이 열립니다. 틀려도 부담 없이 `다음 문제 →`로 이어집니다.
4. **어순 배열** — 조각을 누르면 답 칸으로, 답 칸의 조각을 누르면 다시 아래로 돌아옵니다. 정답 확인 후 조각별 정오(`✓`/`✕`)와 바른 문장을 보여 줍니다.
5. **결과 화면** — 20문항 완주 후 A·B 최종 점수(우승 왕관·무승부 표시, 점수판 `+1`/`−1`과 실시간 연동), **보너스 2인 역할극 미션 카드**(역할 A/B, 꼭 넣어 볼 표현 7개), `처음부터 다시 풀기`(점수·답안 초기화, 이름 유지).
6. **레이아웃** — 데스크톱 1280×720에서 20문항·해설·결과 화면 모두 스크롤 없이 한눈에 들어오고, 모바일 390×844에서도 가로 넘침 없이 반응형으로 표시됩니다. 외부 의존성 0(단일 `index.html`).

## 시험지 PDF (선생님·학생 배포용)

- `downloads/맛있는주니어중국어2권_총복습시험지_학생용.pdf` — A4 2쪽, 정답·해설 없음 (이름·날짜·점수 칸, Part 1~2 / Part 3~4 + 보너스 미션 카드)
- `downloads/맛있는주니어중국어2권_총복습시험지_정답및해설.pdf` — A4 2쪽, 빠른 정답표(1~20), 문항별 정답·해설·지도 팁, Part 4 부분점수, 채점 가이드, 틀린 번호별 복습 처방, 보너스 모범 대화·지도 팁
- 미리보기: `work/junior-chinese-2-review/pdf_student_p1.png` ~ `pdf_teacher_p2.png`

## 파일

```
work/junior-chinese-2-review/
  data/questions.json        20문항·보너스 미션 단일 데이터 원본(한자·병음·해설)
  tools/template.html        웹퀴즈 템플릿 (CSS·JS 인라인)
  tools/build_web.py         template + data → gh-pages/junior-chinese-2-review/index.html
  tools/build_pdf.py         data → 학생용/선생님용 HTML → PDF + 미리보기 PNG + 레이아웃 진단
  tools/normalize_pinyin.py  병음 음절별 표기 변환(pypinyin + 경성·儿化 예외)
  tools/verify_data.py       데이터 전수 검증(구성·정답 분포·병음 pypinyin 대조)
  tools/validate_pdf.py      PDF 검증(쪽수·A4·문항/해설 수록·학생용 정답 비노출)
  test_e2e.py                Playwright E2E 검수 (177 checks, 데스크톱·모바일 포함)
  e2e_local.log / e2e_live.log   로컬·라이브 E2E 결과 로그
  pdf_validation.log         PDF 검증 로그
  preview_*.png              웹퀴즈 미리보기(1280×720, 모바일 390×844)
  preview_live/              라이브 E2E 스크린샷
  pdf_*.png                  PDF 미리보기(144dpi)
work/gh-pages/junior-chinese-2-review/
  index.html                 배포 본체 (단일 파일)
  README.md
```

## 재현

```bash
cd work/junior-chinese-2-review
python3 tools/verify_data.py      # 데이터 검증
python3 tools/build_web.py        # 웹퀴즈 빌드
python3 tools/build_pdf.py        # 시험지 PDF 빌드 + 레이아웃 진단
python3 tools/validate_pdf.py     # PDF 검증
# 로컬 E2E (work/gh-pages 루트를 http.server 로 서빙)
(cd ../gh-pages && python3 -m http.server 8766 --bind 127.0.0.1 &)
BASE=http://127.0.0.1:8766/junior-chinese-2-review/ OUT=$PWD python3 test_e2e.py
# 라이브 E2E
BASE=https://lek3701-dotcom.github.io/junior-chinese-2-review/ OUT=$PWD/preview_live python3 test_e2e.py
```

## 검증 결과

- 데이터 검증: 20문항 · 객관식 15(정답 분포 ①4 ②4 ③4 ④3) · 어순 5 · 병음 pypinyin 대조 차이 26건은 모두 표준 표기 차이(경성 `gē ge`, `shéi`, `nǎr`, `xiè xie`, `bú kè qi`, `duì bu qǐ`, `wá wa`, `yí ge`)로 확인
- 로컬 E2E: 177 / 177 통과 (`e2e_local.log`)
- 라이브 E2E: 결과는 `e2e_live.log` 참고
- PDF 검증: 전 항목 통과 (`pdf_validation.log`), 레이아웃 여유 학생용 1쪽 24.6mm·2쪽 3.0mm / 선생님용 1쪽 17.4mm·2쪽 14.3mm, 글자 잘림·겹침 0건
