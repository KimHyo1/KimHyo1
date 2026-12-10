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

통계와 머신러닝으로 데이터를 해석하는 법을 배웠고, 지금은 그 위에서 **사용자가 실제로 쓰는 AI 애플리케이션**을 만듭니다.
결과만큼 **결과를 만든 조건**을 설명하려고 합니다. 틀린 답과 실패한 실행에서 다음 설계의 단서를 찾습니다.

- 🎓 강원대학교 데이터사이언스 전공 · 2026.08 졸업
- 🏫 삼성청년SW·AI아카데미(SSAFY) 16기 · Python 트랙 교육 중
- 🧪 관심사: RAG 검색 품질, 에이전트 실행 관측, 모델 오답 분석
- 📝 설계·실험 기록은 [Velog](https://velog.io/@kyish2001)에 남깁니다

<br>

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🗂️ CodeMap
**저장소의 구조를 읽고, 코드로 답하는 RAG**<br>
<sub>2026.06 · 4인 팀 · 백엔드 · RAG 파이프라인 담당</sub>

GitHub 저장소 분석부터 온보딩 문서·코드 Q&A까지. 함수·클래스 경계를 보존하는 **AST 청킹**을 설계했습니다.

> 완전 함수 포함률 **AST 65%** vs 고정 길이 10~40%

`FastAPI` `LangGraph` `pgvector`

[상세 보기 →](https://kimhyo1.github.io/cv/codemap.html) · [Repository](https://github.com/kosa-biz-codemap/CodeMap)

</td>
<td width="50%" valign="top">

### 🖼️ Kaggle VQA
**틀린 문항에서 개선의 방향을 찾다**<br>
<sub>SSAFY 16기 · 5인 팀 · 검증 · 오답 분석</sub>

오답이 **저확신 문항에 집중**된다는 점을 찾아, 다른 모델의 합의로 선택적으로 보정했습니다. 첫 제출 91.420%에서 시작했습니다.

> Public **96.901%** · Private 96.782%

`Qwen3.5` `QLoRA` `Confidence routing`

[상세 보기 →](https://kimhyo1.github.io/cv/vqa.html)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏟️ 서울 플레이북
**출처를 확인한 답변만 전달하다**<br>
<sub>SSAFY AI 코어프로젝트 · 개인</sub>

서울 공공 체육시설 예약 정보를 공식 근거와 함께 안내합니다. 인용 검증에 실패하면 **답변을 보류**합니다.

> 예약 서비스 **457개** · 장소 그룹 100개

`LangGraph` `ChromaDB` `FastAPI`

[상세 보기 →](https://kimhyo1.github.io/cv/playbook.html)

</td>
<td width="50%" valign="top">

### 📅 Study Planner
**계획을 세우고, 실행을 돌아보다**<br>
<sub>SSAFY AI 코어프로젝트 · 개인</sub>

시험일과 실제 학습 속도로 계획을 만들고, 완료한 범위는 보존한 채 재계획합니다. **독립 로깅 에이전트**가 반복 호출과 과다 재계획을 관찰합니다.

`LangGraph` `FastAPI` `Vue` `SQLite`

[상세 보기 →](https://kimhyo1.github.io/cv/study-planner.html)

</td>
</tr>
</table>

<details>
<summary><b>📊 학부 데이터 분석 · 그 밖의 프로젝트</b></summary>
<br>

| 프로젝트 | 분야 | 내용 |
| --- | --- | --- |
| [영주시 셔틀 노선](https://kimhyo1.github.io/cv/research.html) | 공간 | 교통 취약 경로당 14곳 선별 → 군집화·도로망 탐색으로 병원 연결 노선 제안 |
| [강릉 강수량 예측](https://kimhyo1.github.io/cv/research.html) | 시계열 | 59개월 관측 자료의 계절성 분석, SARIMA로 12개월 예측 |
| [리뷰 감성 분석](https://kimhyo1.github.io/cv/research.html) | 텍스트 | 감성 분류 + 핵심어 추출로 답글 초안 구성, 오분류 사례 확인 |
| [Gumi LocalHub](https://github.com/KimHyo1/7team7) | 웹 | 3인 팀 · AI 여행 추천 + 게임형 여행 시뮬레이션 (Vue 3) |
| [청도팜 세일즈 코파일럿](https://github.com/KimHyo1/chungpodo1105) | 해커톤 | 청도 바이브코딩 해커톤 · 농가 출하 전략 제안 AI 웹앱 |

</details>

<br>

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img src="./assets/stack-light.svg" width="100%" alt="AI·LLM: Python, LangChain, LangGraph, Hugging Face, RAG, QLoRA / Backend·DB: FastAPI, Spring Boot, MyBatis, PostgreSQL·pgvector, ChromaDB, SQLite, Oracle / Data: pandas, scikit-learn, statsmodels, Jupyter / Web·Tools: Vue, React, Next.js, Git, Docker, GitHub Actions, n8n">
</picture>

<br>

## Awards & Certifications

- 🏅 **Upstage AI 해커톤 장려상** (2025) — 4인 팀 팀장, 소상공인 블로그 자동화 워크플로 설계
- 📜 **ADsP** 데이터분석 준전문가 (2024.09)

<br>

<p align="center">
  <sub>설계의 이유와 실험의 조건을 함께 기록합니다 · <a href="mailto:kyish2001@gmail.com">kyish2001@gmail.com</a></sub>
</p>
