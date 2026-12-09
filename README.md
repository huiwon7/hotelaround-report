# 호텔어라운드 평창 — 매출 현황 보고

정적 HTML 리포트 (공개본). GitHub Pages로 배포됩니다.

- `index.html` — 보고서 단일 파일 (자체 완결형: 인라인 SVG 차트 포함)
- 대외비(재무 진단·제휴 딜 조건)는 이 공개본에 포함되지 않습니다.

## 검색 수요 × 매출 실적 교차 분석

`search/` — NAVER 검색 수요(18개 키워드 24개월)를 위 매출 실적과 맞대어 본 리포트.
공개 URL: <https://huiwon7.github.io/hotelaround-report/search/>

- `search/index.html` — 자체 완결형 단일 파일 (인라인 SVG 차트 15종, 라이트/다크 대응)
- `search/report.pdf` — 같은 내용의 A4 21페이지 PDF
- 수치 출처는 이 저장소의 `index.html`(매출·점유율)과 NAVER 데이터랩·검색광고 API(검색량)입니다.

## 숙박 수요 키워드 36개월 분석

`demand/` — 숙박 의도 키워드 10개만 추려 3년치(2023-08~2026-07)를 실측한 리포트.
공개 URL: <https://huiwon7.github.io/hotelaround-report/demand/>

- `demand/index.html` — 자체 완결형 단일 파일 (인라인 SVG 차트 4종, 라이트/다크 대응)
- 위 `search/` 리포트가 18개 키워드 24개월을 다뤘다면, 이쪽은 **숙박 수요와 직접
  연결된 10개**로 좁히고 구간을 36개월로 늘린 것입니다. 10개 중 3개는 3년 내내
  검색량이 관측되지 않아 "수요 없음"으로 판정됩니다.
- 매출·점유율 수치는 `search/`와 같은 출처를 씁니다.

## 11월 마감 — 개인·단체 진단

`november/` — PMS 원장(Sales On the Book 11/2026)의 일자별 개인(FIT)·단체(Group) 값으로
11월 주중을 누가 채웠는지 본 페이지.
공개 URL: <https://huiwon7.github.io/hotelaround-report/november/>

- `november/index.html` — 자체 완결형 단일 파일 (인라인 SVG 차트, 라이트/다크 대응)
- 생성: 분석 도구 저장소의 `src/build_november_page.py`

## 강원 겨울 프로모션 동향 2026–27

`winter-promo/` — 강원 리조트·호텔 21곳의 2026–27 겨울 숙박 패키지(평창권 11 · 강원 10)를
판매·투숙 달력, 구성품 비교, 시작가, 출처 링크로 정리한 페이지 (2026-12-09 기준).
공개 URL: <https://huiwon7.github.io/hotelaround-report/winter-promo/>

- `winter-promo/index.html` — 자체 완결형 단일 파일 (HTML 막대 차트, 라이트/다크 대응)
- 공식 상품 페이지·보도자료·언론 보도만 출처로 썼고, 내부 수치는 넣지 않았습니다. 끝에 호텔어라운드 평창 적용 아이디어(추론)를 붙였습니다.
