<p align="center">
  <a href="https://kimhyo1.github.io/cv/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
      <img src="./assets/header-light.svg" width="100%" alt="김효 Kim Hyo — AI Application Developer. 데이터를 이해하고, AI를 만듭니다.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://kimhyo1.github.io/cv/"><img src="./assets/btn-portfolio.svg" height="40" alt="Portfolio"></a>
  <a href="https://kimhyo1.github.io/cv/resume.html"><img src="./assets/btn-resume.svg" height="40" alt="Resume"></a>
  <a href="mailto:kyish2001@gmail.com"><img src="./assets/btn-email.svg" height="40" alt="Email"></a>
  <a href="https://velog.io/@kyish2001"><img src="./assets/btn-velog.svg" height="40" alt="Velog"></a>
</p>

<br>

## About

데이터 분석으로 문제를 정의하고, 실제로 동작하는 AI 서비스로 구현하는 **근거 있는 개발자**입니다.
결과만큼 **결과를 만든 조건**을 함께 기록하고, 측정하지 않은 성과는 적지 않습니다.

- 🎓 강원대학교 데이터사이언스 전공 · 2026.08 졸업 — 통계, 머신러닝·딥러닝, 텍스트마이닝, 시공간 분석
- 🏫 삼성청년SW·AI아카데미(SSAFY) 16기 · Python 트랙 교육 중
- 🔁 데이터사이언스에서 출발해 Java·Spring부터 새로 익히며 백엔드·AI 애플리케이션으로 넓혀 왔습니다
- 🧪 관심사: RAG 검색 품질, 에이전트 실행 관측, 모델 오답 분석, LLM 출력 검증

<br>

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🗂️ CodeMap
**저장소의 구조를 읽고, 코드로 답하는 RAG**<br>
<sub>2026.06 · 4인 팀 · 백엔드 · 커밋 64개</sub>

GitHub 저장소를 분석해 온보딩 문서와 코드 Q&A를 제공합니다. 단어 단위 청킹이 함수를 중간에 자르는 문제를 보고 기획 단계에서 **Python AST 청킹을 제안·구현**했고, import 관계 분석·계층형 요약·임베딩 파이프라인까지 맡았습니다.

> 정답 함수를 온전히 담은 청크 검색률 **AST 65%** vs 고정 길이 10~40%<br><sub>사후 재현 실험 · BM25 top-5 · 질문 20개</sub>

`FastAPI` `LangGraph` `pgvector` `pytest CI`

[상세 보기 →](https://kimhyo1.github.io/cv/codemap.html) · [Repository](https://github.com/kosa-biz-codemap/CodeMap)

</td>
<td width="50%" valign="top">

### 🖼️ Kaggle VQA
**틀린 문항에서 개선의 방향을 찾다**<br>
<sub>SSAFY 16기 · 5인 팀 · 검증·오답 분석 · 대표 모델</sub>

분석한 오답의 **80%가 확신도 0.9 미만** 문항에 몰려 있다는 점을 찾아, 저확신 문항만 8B·27B 모델의 합의로 보정하는 라우터를 만들었습니다. 업스케일 적용 시 0.9705였지만 **테스트 데이터 증강 금지 규정**에 따라 제외했습니다.

> 목표 0.95 → Public **96.901%** · Private 96.782%<br>오답률 8.58% → **3.10%** <sub>(약 64% 감소)</sub>

`Qwen3.5-9B` `4bit QLoRA` `Confidence routing`

[상세 보기 →](https://kimhyo1.github.io/cv/vqa.html)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏟️ 서울 플레이북
**출처를 확인한 답변만 전달하다**<br>
<sub>SSAFY AI 코어프로젝트 · 개인</sub>

서울 공공 체육시설 예약 정보를 공식 근거와 함께 안내합니다. 범위 필터 검색 → 근거 기반 생성 → **인용 검증**을 거치고, 검증에 실패하면 답변을 보류합니다. 응답 시간 목표 초과도 숨기지 않고 기록했습니다.

> 예약 서비스 **457개** · 청크 1,580개 · 자동 테스트 **148개**

`LangGraph` `ChromaDB` `FastAPI` `MMR`

[상세 보기 →](https://kimhyo1.github.io/cv/playbook.html)

</td>
<td width="50%" valign="top">

### 📅 Study Planner
**계획을 세우고, 실행을 돌아보다**<br>
<sub>SSAFY AI 코어프로젝트 · 개인</sub>

시험일·교재 분량·실제 학습 속도로 일별 계획을 만들고, 완료 범위를 보존한 채 재계획합니다. **독립 로깅 에이전트**가 반복 호출·과다 재계획을 규칙으로 평가하고, 외부 조회가 실패해도 직접 입력으로 이어갑니다.

> 공공데이터포털 · YES24 · Q-Net · 카카오 로컬 API 연동

`LangGraph` `FastAPI` `Vue` `SQLite` `Docker`

[상세 보기 →](https://kimhyo1.github.io/cv/study-planner.html)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏅 블로그 자동화 워크플로
**Upstage AI 해커톤 장려상**<br>
<sub>2025 · 4인 팀 · 팀장</sub>

소상공인의 마케팅 부담을 줄이는 블로그 자동화. 1차 범위는 네이버 블로그로 잡되 다른 플랫폼으로 넓힐 수 있게 구조를 열어 두었고, AI 초안이 메뉴·가격·위치를 지어내는 문제를 **검색증강 + 검토 루프 + 위치 직접 입력**으로 줄였습니다.

> 근거 없는 정보 포함 초안 절반 이상 → **약 10%**<br><sub>초안 약 20개 수기 검수 결과</sub>

`n8n` `Solar Pro 2` `FastAPI` `Naver Blog`

</td>
<td width="50%" valign="top">

### 💬 증권 커뮤니티 댓글 정제·증강
**JSON이 맞는 것과 의미가 맞는 것은 다르다**<br>
<sub>SSAFY 16기 · 2인 팀 · 전처리·증강·통합 담당</sub>

LLM 증강 문장에 원문에 없는 투자 행동 조언이 붙는 문제를 발견해, 원문·증강 쌍을 대조하는 **의미 검증 단계**를 추가했습니다. 탈락 문장만 1회 재생성하고, 재검증 실패 시 저장하지 않습니다.

> 자동 테스트 **46개** · 단계별 저장으로 원본 보존

`Django` `Selenium` `LLM`

</td>
</tr>
</table>

<details>
<summary><b>📊 학부 데이터 분석 · 그 밖의 프로젝트</b></summary>
<br>

| 프로젝트 | 내용 |
| --- | --- |
| [영주시 셔틀 노선](https://kimhyo1.github.io/cv/research.html) | `학부 · 2025` 경로당 335곳 중 정류장과 1km 넘게 떨어진 14곳 선별 → KMeans·도로망 최단경로로 병원 연결 노선안 5개 제안 |
| [강릉 강수량 예측](https://kimhyo1.github.io/cv/research.html) | `학부 · 2인 팀` 59개월 관측 자료의 계절성 분석, SARIMA로 12개월 예측 |
| [리뷰 감성 분석](https://kimhyo1.github.io/cv/research.html) | `학부 · 2025` KR-FinBert 감성 분류 + 핵심어 추출로 리뷰 답글 초안을 만드는 Gradio 데모 |
| [Gumi LocalHub](https://github.com/KimHyo1/7team7) | `3인 팀` AI 여행 추천 + 게임형 여행 시뮬레이션 (Vue 3 · OpenAI · Netlify) — 지도 연동·전체 구조 설계 담당 |
| [Pinterior](https://github.com/Minji6/pinterior) | `4인 팀 · 2주` Pinterest 클론 — 핀·저장 도메인 백엔드 API 6개, 피드 무한 스크롤·핀 상세·공통 카드 컴포넌트 (Spring Boot · MyBatis · Oracle · Next.js) |
| ThRead 도서 커뮤니티 | `2인 팀` 팔로우·장르 필터·LLM 도서 추천 — 순위만 모델에 맡기고 근거는 도서 데이터에서, 통신 실패 시 대체 추천 (Django) |
| [청도팜 세일즈 코파일럿](https://github.com/KimHyo1/chungpodo1105) | `해커톤 · 2인 팀` 농가 출하 전략 제안 AI 웹앱 — AI·백엔드·Azure 배포 담당, Microsoft Agent Framework로 작물 위험·출하 계획 에이전트 구성 |

</details>

<br>

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img src="./assets/stack-light.svg" width="100%" alt="AI·LLM: Python, LangChain, LangGraph, Hugging Face, QLoRA, RAG / Automation: n8n, Upstage Solar API, Claude Code / Backend: FastAPI, Django, Spring Boot, MyBatis / Database: PostgreSQL·pgvector, ChromaDB, SQLite, Oracle, Supabase / Data: pandas, scikit-learn, statsmodels, PyTorch, Jupyter / Front·App: Vue, React, Next.js, React Native, Expo / DevOps: Git, Docker, GitHub Actions, pytest, Netlify">
</picture>

<br>

## Awards & Activities

- 🏆 **교내 기업분석 공모전 대상** — 한샘 기업 분석·전략 제안 (2인 팀)
- 🏆 **교내 비즈니스 문서 작성 공모전 대상** — AI 사업 문서 작성
- 🏅 **생성형 AI 활용 노하우 공모전 장려상** (2026) — 강원 지역
- 🏅 **Upstage AI 해커톤 장려상** (2025) — 4인 팀 팀장, 소상공인 블로그 자동화 워크플로 설계
- 📜 **ADsP** 데이터분석 준전문가 (2024.09)
- 🎬 **SSAFYcial 기자단** — AI 영상으로 SSAFY 17기 모집 릴스·기사 제작

<br>

<p align="center">
  <sub>설계의 이유와 실험의 조건을 함께 기록합니다 · <a href="mailto:kyish2001@gmail.com">kyish2001@gmail.com</a></sub>
</p>
