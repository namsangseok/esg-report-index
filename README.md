# ESG 지속가능경영보고서 공시 인덱스 (공개 페이지)

국내 상장사 지속가능경영보고서 공시를 검색·필터·정렬하고, **KRX 원본 공개 PDF**로 바로 이동하는 단일 페이지 대시보드.

- `index.html` — 자체완결 정적 페이지. 모든 PDF 링크는 KRX(ESG포털·KIND) 원본 서버로 연결됩니다.
- 데이터는 비공개 파이프라인(`esg-report-collector`)의 `data/index.csv`에서 생성됩니다.
- 갱신: 파이프라인 저장소에서 `python src/build_public_dashboard.py` 실행 → 이 저장소의 `index.html`이 갱신되면 커밋·푸시.

지속가능경영보고서 공시 인덱스 · 아모레퍼시픽 지속가능경영센터 남상석
