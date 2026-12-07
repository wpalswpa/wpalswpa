# 이제민

**모델 점수에서 멈추지 않고, 쓰는 사람이 그 답을 믿어도 되는지까지 재는 개발자입니다.**

## 대표 작업

### 1. [피넛: 보험 약관 구조화·검색·인용 검증 AI 서비스](https://github.com/wpalswpa/pnut-rag-evidence)

`Python` `FastAPI` `PostgreSQL` `문서 파싱` `MCP` `QLoRA`

보험 가입자의 보장 질문에 공식 약관 근거를 찾아 답하는 개인 서비스입니다. 약관이 천 쪽을 넘고 표가 복잡해, 기본 RAG 대신 수집·파싱·검색·평가 파이프라인을 직접 설계했습니다.

- **수집·정제·적재:** 보험사 20곳 공시실에서 `robots.txt`와 요청 간격을 지키며 약관·분쟁사례 1,304건(특약 58,973개)을 PostgreSQL 하나에 담았습니다. 글자와 표를 분리하고 엇갈린 칸만 이미지로 판정해 검증 20쪽의 표 285칸을 모두 맞혔습니다.
- **검색·조회 도구(FastAPI·MCP):** 판본별로 약관을 먼저 골라 다른 약관 섞임을 24건에서 0건으로 줄였고, DB 실행 계획을 고쳐 질문당 검색 시간을 16초에서 1.9초로 줄였습니다. 1,344쪽 약관에서 4단계 조회로 원문의 0.3%(10,704자)만 읽고 지급 조항에 닿았습니다.
- **인용 검증(QLoRA):** 형식 통과율(94%) 뒤에 숨은 거짓 인용을 잡으려 144문항 원문 대조 평가기를 먼저 만들고, 같은 8B 모델의 인용 오류를 10.5%에서 4.8%로 낮췄습니다(악화한 DPO·효과 0인 후처리 가드는 폐기).
- [실제 호출 기록](https://github.com/wpalswpa/pnut-rag-evidence/blob/main/docs/mcp.md) · [답의 근거 대조](https://github.com/wpalswpa/pnut-rag-evidence/blob/main/docs/answer-check.md)

### 2. [페이스메이커: 리그 오브 레전드 실시간 승률·코칭 앱](https://github.com/wpalswpa/lol-pacemaker)

`Python` `ONNX` `MLOps` `AWS Lightsail` `데스크톱 앱`

경기 중 2초마다 승률과 다음 행동을 화면에 띄워 주는 데스크톱 앱입니다.

- **모델 선택(4인 팀):** 9,879경기에서 모델 8종을 비교해, 킬·골드 다중공선성(상관 0.92)을 규명하고 확률이 덜 극단적인 로지스틱 회귀를 골랐습니다(극단 확률 경기 4.9% 대 63.6%).
- **AWS 서버 서빙과 교체 관문(개인):** 모델을 ONNX로 바꿔 AWS Lightsail에서 서빙했습니다. 단순 규칙보다 확률 오차가 작고 ONNX 변환 오차가 0.0001 이하일 때만 코드 재배포 없이 교체되며, 문제 시 16초 만에 되돌립니다.
- **로컬 앱 전환(개인):** 2초마다 서버를 부르는 지연·비용을 없애려 ONNX 추론(1ms 미만)을 앱 안으로 옮겼습니다. Riot API로 최신 한국 랭크 경기를 모아 다시 학습해 Windows·macOS 설치판을 공개했습니다.
- [모델 학습(팀)](https://github.com/wpalswpa/lol-win-prediction) · [AWS 서버 판](https://github.com/wpalswpa/lol-pacemaker-mlops) · [설치판 v0.2.2](https://github.com/wpalswpa/lol-pacemaker/releases/tag/v0.2.2)

### 3. [우리 아이 미술관: 비동기 AI 3D 전시 서비스](https://github.com/wpalswpa/kids-art-museum-serving-evidence)

`PyTorch` `U-Net` `TypeScript` `Docker Compose` `CI`

아이가 그린 종이 그림을 움직이는 3D 작품으로 바꿔 전시하는 서비스입니다. 팀에서 API·작업 큐·실패 처리 규칙과 Docker Compose 구성을 맡았고, 경량 분할 모델은 개인으로 학습했습니다.

- **비동기 대기·실패 분기:** 최대 7분 걸리는 변환 동안 원본 그림을 먼저 전시하고, 품질 미달(대체 결과)과 서버 오류(최대 3회 재시도)를 분리해 장애 주입 10건에서 오분류 0건을 확인했습니다.
- **자체 경량 모델(PyTorch U-Net):** 19.3초(6.2GB) 걸리던 공개 모델 대신 상업 허용 데이터만으로 직접 학습해 0.45초(0.74GB)로 줄였고, 오류 분석으로 공개 손그림 60장 IoU를 0.66에서 0.79로 높였습니다.
- [공개 재현](https://github.com/wpalswpa/kids-art-museum-serving-evidence) · [분할 모델 PR](https://github.com/kids-gallery/uri-gallery/pull/91) · [팀 저장소](https://github.com/kids-gallery/uri-gallery)

### 4. [상담 음성 전사와 LLM 우울 위험 분류: 학술대회 발표 연구](https://github.com/wpalswpa/stt-llm-depression-screening)

`Whisper` `LLM 분류` `평가 검증`

2025 한국통신학회(KICS) 하계종합학술발표회 제1저자 발표(비임상 연구)입니다.

- 상담 음성 5,000건을 전사해 GPT-3.5-turbo와 GPT-4o를 비교했고, GPT-4o가 정밀도(0.82)는 높지만 재현율(0.19)이 낮아 실제 위험군을 많이 놓친다는 한계를 확인했습니다. 평균 점수 하나 대신 놓침과 오탐을 따로 재는 기준을 세운 계기가 됐습니다.

## 다룬 것

| 영역 | 도구 |
|---|---|
| 데이터·LLM | Python, PostgreSQL·pgvector, 문서 파싱, MCP, RAG, QLoRA |
| 모델·배포 | scikit-learn, PyTorch, ONNX Runtime, Whisper, GitHub Actions, AWS Lightsail, Docker Compose |
| 서비스 | FastAPI, TypeScript, Express, OpenAPI, Playwright, pytest |
