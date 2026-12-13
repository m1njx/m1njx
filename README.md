<div align="center">

<img src="assets/profile-banner.svg" width="100%" alt="Minje Kang — Data, Models, Real Products"/>

# 강민제 · Minje Kang

**데이터 분석과 ML 모델링을 실제 서비스로 연결하는 개발자입니다.**

모델 성능뿐 아니라 데이터 검증, 재현 가능한 실험, 서비스의 안정성을 함께 고민합니다.

연암공과대학교 스마트소프트웨어과 재학

[![Email](https://img.shields.io/badge/minje7240@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:minje7240@naver.com) [![Gmail](https://img.shields.io/badge/kange724086@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kange724086@gmail.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/민제-강-88566b3bb/)

</div>

---

## Projects

### ⚾ WAGLE BASEBALL

**함께 야구 보고, 함께 기억하는 회원 전용 클럽하우스**

KBO 10개 구단 팬을 위한 직관 일정·참석 응답·기록·디지털 티켓북·사진 갤러리 서비스입니다. 개인별 직관 통계와 시즌 회고, AI 야구 어시스턴트, 2인 동반 직관 추억 앨범을 제공합니다.

**회원 전용 아카이브** · 공동 위키 · 비공개 미디어

<details>
<summary>구현과 검증 살펴보기</summary>

- **공동 위키**: 검색·카테고리·문서 간 링크를 지원하고, 버전 기반 편집과 동시 수정 충돌을 처리합니다. 일반 회원에게 편집자 정보를 노출하지 않으며, 관리자는 이력·차이 비교·되돌리기를 관리합니다.
- **WAGLE PARK**: 같은 경기에 참석한 두 사람이 사진과 감상을 연결해 앨범을 만들고, 한쪽이 동의를 철회하면 공유 기록을 비공개로 전환합니다.
- **비공개 미디어 파이프라인**: 업로드 승인과 이미지 가공 상태를 분리하고, WebP 미리보기·썸네일을 생성합니다. 권한과 게시 조건을 확인한 뒤 서명 URL로 제공하며, 가공 실패 시 원본을 보존하고 재시도할 수 있습니다.
- **인증과 접근 제어**: 비밀번호·WebAuthn 패스키, 역할 기반 권한, PostgreSQL RLS와 Redis 기반 요청 제한을 적용했습니다.

</details>

`Next.js` `React` `TypeScript` `Tailwind CSS` `Supabase` `PostgreSQL` `NAVER Cloud Object Storage` `Redis` `WebAuthn` `Playwright`

[![m1njx/our-baseball](assets/repo-our-baseball.svg)](https://github.com/m1njx/our-baseball) · 비공개

<sub>서비스 콘텐츠는 회원 인증과 접근 권한이 필요합니다.</sub>

### 🧠 나만의 AI 지식 창고

**개인 문서와 수집 정보를 근거로 답하는 RAG 챗봇**

뉴스·검색 결과·PDF·TXT를 다국어 임베딩과 FAISS 검색으로 연결합니다. React와 FastAPI를 분리하고, Streamlit UI에서도 공통 코어를 사용합니다.

**출처 기반 RAG** · 대화 문맥 · 지식 인덱스 복구

<details>
<summary>구현과 검증 살펴보기</summary>

- **출처와 최신성**: 답변에 사용한 문서의 출처를 표시하고, 현재 시점의 정보를 묻는 질문에는 오래된 자료를 검색 결과에서 제외합니다. 최근 대화 문맥을 검색과 답변에 반영합니다.
- **지식 관리와 복구**: 문서 업로드·삭제와 배치 임베딩을 지원합니다. 인덱스·문서·메타데이터를 세대 단위로 검증하고 활성 포인터를 원자적으로 전환하며, 손상 시 유효한 세대를 복구합니다.
- **응답과 안정성**: SSE 스트리밍, Gemini → LM Studio → OpenAI 폴백, HMAC 서명 세션, 저장소 잠금, 프롬프트 인젝션 완화와 출력 필터링을 적용했습니다. 제공자 전환은 첫 응답 조각을 보내기 전에 수행합니다.

</details>

`Python` `FastAPI` `React` `Vite` `FAISS` `Sentence-Transformers` `Gemini API` `OpenAI API` `LM Studio`

[![m1njx/ai_chat_bot](assets/repo-ai_chat_bot.svg)](https://github.com/m1njx/ai_chat_bot)

### 📷 AI Camera

**아이폰 온디바이스 장면 분석과 프리뷰 노출 보정 프로토타입**

카메라 프레임을 기기에서 분석하고 선택한 촬영 모드에 맞춰 프리뷰 노출을 조정합니다. AI 보정은 기본적으로 꺼져 있으며 녹화 중에는 장면 분석만 수행합니다.

**온디바이스 분석** · 촬영 모드별 노출 보정 · 녹화 중 분석 전용

<details>
<summary>구현과 검증 살펴보기</summary>

- **분석과 보정**: 기기에서 카메라 프레임을 분석하고, 선택한 촬영 모드에 맞춰 프리뷰 노출을 조정합니다. 녹화 중에는 장면 분석만 수행합니다.
- **검증 범위**: iPhone 17 Pro의 세 렌즈에서 AI 전환을 확인했습니다. 실제 명암 변화에 따른 노출 조정과 장시간 비교는 추가 검증이 필요합니다.

</details>

`Swift` `SwiftUI` `AVFoundation`

[![m1njx/AI_Camera](assets/repo-AI_Camera.svg)](https://github.com/m1njx/AI_Camera) · 비공개

---

## Data & ML

### 🛡️ SafeVision AI 2026

**현장 사진에서 위험 유형·근거·예방수칙을 생성하는 오프라인 AI 에이전트**

K-water AI 챌린지에서 산업 현장 사진 한 장으로 위험 코드(11종), 관측 근거, 예방수칙, 법령 출처, 위험성 수준을 JSON으로 생성하는 에이전트를 개발했습니다. 인터넷이 차단된 L4 GPU 1장 환경에서 Public 1,800초 안에 실행되어야 합니다.

**K-water AI 챌린지** · 최종 제출 Public **56.39** · 베이스라인 42.04 대비 +14.35

<details>
<summary>구현과 검증 살펴보기</summary>

- **모델과 성능**: 공식 베이스라인(Qwen3-VL-4B) 위에 11코드 판정 LoRA, DINOv2·SigLIP2 특징 기반 ASL 헤드, 법령 조문 RAG, 규칙 기반 안전 문장 후처리를 결합했습니다. 공식 Public 점수를 42.04에서 **56.39**(G1 v7.5X)까지 올렸고, 이를 최종 제출물로 지정했습니다. 목표였던 80점에는 도달하지 못했습니다.
- **실험과 실패 기록**: 사전등록 후 제출하고, 로컬 사전 예측이 공식 점수와 크게 어긋난 사례(SUB020 −10.06점)와 시간 제한 초과로 채점에 실패한 사례(E04)를 원인과 함께 남겼습니다. 마지막 밀도 후보 두 개(52.91·55.74)는 최고점을 넘지 못해 채택하지 않았습니다.
- **보관 범위**: 코드·보고서·검증 기록만 담은 비공개 아카이브입니다. 제출 ZIP, 모델 가중치, 대회 제공 데이터와 외부 데이터 원본은 포함하지 않습니다.

</details>

`Python` `PyTorch` `Transformers` `PEFT (LoRA)` `Qwen3-VL` `DINOv2` `SigLIP2` `scikit-learn` `CatBoost`

[![m1njx/kwater-challenge-2026](assets/repo-kwater-challenge-2026.svg)](https://github.com/m1njx/kwater-challenge-2026) · 비공개

### 🚧 CityFlow AI

**도로 파손 민원 위험 평가와 보수 우선순위 분석**

2026 연암 AI 해커톤에서 팀 트러블메이커가 개발한 행정 지원 도구입니다. 도로 파손 민원 **7,594건**을 바탕으로 미처리 민원의 위험을 평가하고 잔여 예산 안에서 보수 전략을 비교합니다.

**구름 AI 해커톤 대상** · 위험 분석 · 예산 비교 · 보고서

<details>
<summary>구현과 검증 살펴보기</summary>

- **분석과 탐색**: 민원 위치와 위험 등급을 지도에서 확인하고, 개별 위험 평가와 예산별 보수 우선순위를 살펴볼 수 있습니다.
- **보고서와 검증**: 계산 근거와 가정, 한계를 포함한 평가서와 종합 보고서를 생성합니다. 제출본에는 API·위험 분석·예산 계획·보고서 스모크 테스트가 포함됩니다.

</details>

`Python` `scikit-learn` `OpenAI API`

[![hackathon-202611-ai-troublemaker/troublemaker](assets/repo-troublemaker.svg)](https://github.com/hackathon-202611-ai-troublemaker/troublemaker) · 비공개

### 🌱 EcoJeju-Agent

**제주 생활폐기물 공공데이터 분석 AI Agent**

자연어 질문에 맞춰 제주 지역·지표를 선택하고 공공 배출시설과 인구 데이터를 분석합니다. 결과와 함께 출처, 기준 시점, 한계와 실행 과정을 확인할 수 있습니다.

**출처 기반 분석** · 도구 호출 · 결과 다운로드

<details>
<summary>구현과 검증 살펴보기</summary>

- **분석과 설명**: 크린하우스와 재활용 수거함 등 등록 자료를 조회·집계하고, 근거가 부족한 경우 추정 대신 답변을 제한합니다.
- **실행과 검증**: 오프라인 규칙 기반, 모의 모델, 승인된 GPT 연동 모드를 분리하고 분석 결과·계획·실행 기록을 내려받을 수 있도록 구성했습니다.
- **보관 범위**: 데이터와 일부 배포 구성요소가 제외된 코드 사본으로, 저장소만으로 실행 재현을 보장하지 않습니다.

</details>

`Python` `Pandas` `Streamlit` `OpenAI Responses API`

[![m1njx/EcoJeju-Agent-2026](assets/repo-EcoJeju-Agent-2026.svg)](https://github.com/m1njx/EcoJeju-Agent-2026)

### ⚾ 투구 제구 성공 확률 예측

**5인 팀에서 예측 파이프라인 한 축과 실험·검증 체계 담당**

147만 행의 투구 데이터로 제구 성공 확률을 예측했습니다. LightGBM·XGBoost·CatBoost와 PyTorch MLP를 결합한 **25모델 앙상블**을 구성했습니다.

**LG Aimers 9기** · 25모델 앙상블 · Public LB **+146.8**

<details>
<summary>구현과 검증 살펴보기</summary>

- **피처와 성능**: as-of 누적 피처 분해로 Public LB **+146.8**을 기록했습니다. 본인 최고 전체 제출 점수는 **1,114.74**, 담당 파이프라인 단독 점수는 **1,032.14**입니다.
- **검증과 재사용**: 시계열 CV·확률 보정·행 독립성 감사를 수행하고, 제출물 검사·행 독립성 검사·블렌드 계산 도구 3종을 분리했습니다.
- **실험 기록**: 채택 31종·기각 17종·보류 4종, 총 **52종 기법**을 코드와 판정 근거로 남겼습니다.

</details>

`Python` `Pandas` `NumPy` `SciPy` `scikit-learn` `LightGBM` `XGBoost` `CatBoost` `PyTorch`

[![m1njx/aimers-pitch-control](assets/repo-aimers-pitch-control.svg)](https://github.com/m1njx/aimers-pitch-control)

### 📊 코로나19 초과사망 다차원 분석

**국가데이터 활용대회 · 분석에서 대시보드와 정책 보고서까지**

통계청 MDIS 사망원인통계(2016–2024년, 집계 후 약 123만 행)를 분석하고 고령층 보호를 위한 3단계 정책을 제안했습니다.

**재현 가능한 분석** · 민감도 검증 · PDF 보고서 자동화

<details>
<summary>구현과 검증 살펴보기</summary>

- **분석**: 2017–2019년 동월 평균을 기준선으로 2020–2024년 누적 초과사망 **241,923명**을 산출했습니다. 성별·연령·지역별 분석, OLS 회귀와 민감도 분석을 수행했습니다.
- **재현성**: 분석 스크립트·웹 대시보드·PDF 보고서가 동일한 분석 함수를 사용하도록 구성했습니다. 원자료는 공개 저장소에서 제외하고 합성 데이터 기반 테스트와 CI를 마련했습니다.
- **한계 기록**: 확진자 추정 구간, 잔차 자기상관과 정규성 진단, 연령표준화 미적용을 문서에 명시했습니다.

</details>

`Python` `Pandas` `SciPy` `statsmodels` `Matplotlib` `ReportLab` `FastAPI` `React`

[![m1njx/public-data](assets/repo-public-data.svg)](https://github.com/m1njx/public-data)

### 🗺️ 대구 소상공인 AI 입지 추천

**2026 AI Blockchain Challenge in Daegu · 팀 말괄량이코물이**

공공데이터 7종을 통합해 대구 **150개 행정동·118,357개 점포**의 공간 피처를 구축했습니다. 업종과 타깃 고객층에 따라 지역 간 상대적 입지 적합도를 비교하는 **MCDM 추천 서비스**입니다.

**150개 행정동** · 7종 공공데이터 · 상대적 입지 적합도 비교

<details>
<summary>구현과 검증 살펴보기</summary>

- **추천 엔진**: 수요·타깃인구·경쟁·교통·주차·업종밀집도 6개 지표를 평가합니다. 도시철도 94개 역과 버스 3,981개 정류소를 결합해 대중교통 접근성을 계산합니다.
- **설명과 탐색**: 관측·집계 수치에 근거한 추천 사유, 상위 5개 지역 GIS 지도, 행정동 상세 분석과 CSV 내보내기를 제공합니다.
- **검증**: 저장소에 17개 스위트 **213개 회귀 테스트 통과 기록**을 남겼습니다. 점수는 지역 간 비교 지표이며 실제 매출이나 창업 성공 확률을 예측하지 않습니다.

</details>

`Python` `Pandas` `NumPy` `SciPy` `PyArrow` `GeoPandas` `Shapely` `PyProj` `Folium` `Streamlit`

[![m1njx/daegu-commercial-ai](assets/repo-daegu-commercial-ai.svg)](https://github.com/m1njx/daegu-commercial-ai)

---

## Tech Stack

| 분야 | 주요 기술 |
|---|---|
| iOS | Swift, SwiftUI, AVFoundation |
| 데이터 분석 · ML | Python, Pandas, NumPy, SciPy, scikit-learn, PyTorch, LightGBM, XGBoost, CatBoost |
| 공간 데이터 | GeoPandas, Shapely, PyProj, PyArrow, Folium |
| AI · 검색 | Qwen3-VL, PEFT(LoRA), DINOv2, SigLIP2, Gemini API, OpenAI API, LM Studio, FAISS, Sentence-Transformers, RAG |
| 웹 | React, Next.js, TypeScript, Vite, Tailwind CSS, FastAPI, Streamlit |
| 데이터 · 인프라 · 검증 | PostgreSQL, Supabase, Redis, NAVER Cloud Object Storage, Docker, GCP, Vercel, Playwright |

---

## Activities & Awards

| 기간 | 활동 | 내용 |
|---|---|---|
| 2026.11 – 12 | K-water AI 챌린지 | SafeVision AI · 최종 제출 Public 56.39 |
| 2026.11.28 – 11.29 | 구름 AI 해커톤 | **CityFlow AI · 대상** |
| 2026.06 – 09 | LG Aimers 9기 | DACON 온라인 해커톤 · 투구 제구 성공 확률 예측 |
| 2026.04 – 07 | 국가데이터 활용대회 | 코로나19 초과사망 다차원 분석 및 고령층 보호 정책 제안 |
| 2026.05.09 – 05.10 | 구름 AI 해커톤 | **UniBoard · 대상** |
| 2026.03 – 현재 | 멋쟁이사자처럼 대학 | 웹 개발 및 AI 서비스 개발 활동 |
