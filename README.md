# 이제민

**모델 점수에서 멈추지 않고, 쓰는 사람이 그 답을 믿어도 되는지까지 재는 개발자입니다.**

원본 문서를 모아 정제해 데이터베이스에 쌓고, AI가 어떤 순서로 얼마나 읽을지 도구로 정한 뒤 그 답이 원본과 맞는지 잽니다. 모델은 ONNX로 바꿔 AWS 서버와 앱에 배포하고, 기준을 넘는 모델만 교체되게 합니다.

## 대표 작업

### 1. [피넛: AI가 보험 약관을 찾아 읽는 조회 도구](https://github.com/wpalswpa/pnut-rag-evidence)

`Python` `FastAPI` `PostgreSQL` `문서 파싱` `MCP` `QLoRA`

보험 가입자의 보장 질문에 약관 근거를 찾아 답하는 개인 서비스입니다. 약관 하나는 천 쪽을 넘기도 해서, 통째로 AI에게 주면 다른 상품 내용이 섞이고 분량도 넘칩니다.

- **수집·정제·적재:** 보험사 20곳 공시실에서 `robots.txt`와 요청 간격을 지키며 약관을 모아 PostgreSQL 하나에 1,304건(특약 58,973개)을 담았습니다. 기존 추출기가 읽지 못하던 약관 표는 글자와 표를 따로 읽고 엇갈린 칸만 이미지로 판정해, 검증 20쪽의 표 285칸을 모두 맞혔습니다.
- **검색·조회 도구(FastAPI·MCP):** 판본별로 약관을 먼저 골라 다른 약관 섞임을 24건에서 0건으로 줄였고, 실행 계획을 고쳐 질문당 검색 시간을 16초에서 1.9초로 줄였습니다. 웹 서비스와 MCP 서버가 같은 조회 함수를 쓰며, 1,344쪽 약관에서 네 번 호출로 10,704자(원문의 0.3%)만 읽고 지급 조항에 닿았습니다.
- **답 검증:** 답변 모델은 형식 검사를 94% 통과했지만, 답에 적은 특약 이름·쪽 번호 일부가 약관에 없었습니다. 이 대조를 채점 기준으로 삼아 모델과 학습 예시를 바꿔 21.3%를 4.8%로 줄였습니다.
- [실제 호출 기록](https://github.com/wpalswpa/pnut-rag-evidence/blob/main/docs/mcp.md) · [답의 근거 대조](https://github.com/wpalswpa/pnut-rag-evidence/blob/main/docs/answer-check.md)

### 2. [페이스메이커: 리그 오브 레전드 승률 코치](https://github.com/wpalswpa/lol-pacemaker/releases/tag/v0.2.2)

`ML` `ONNX` `MLOps` `AWS` `데스크톱 앱`

경기 중에 이길 확률과 다음 행동을 띄워 주는 데스크톱 앱입니다. 팀 프로젝트의 모델에서 시작해, 미니프로젝트에서 AWS 서버에 올렸고, 이후 실제로 배포하려고 앱으로 옮겼습니다.

- **모델 선택(4인 팀):** 경기 9,879판으로 모델 8종을 비교했습니다. 정확도가 비슷한 두 모델 중, 확률을 극단으로 몰지 않는 로지스틱 회귀를 골랐습니다(극단 확률 경기 4.9% 대 63.6%).
- **AWS 서버와 교체 관문(미니프로젝트, 개인):** 모델을 ONNX로 바꿔 AWS Lightsail 서버에서 서빙했습니다. 새 모델은 단순 규칙보다 확률 오차가 작고 ONNX 변환 뒤 차이가 0.0001 이하일 때만 올라갑니다. 코드는 그대로 두고 모델만 바꿨고, 옛 모델로 16초 만에 되돌렸습니다.
- **실제 배포(개인):** 경기 중 2초마다 확률을 다시 계산하므로, 모델을 앱 안으로 옮겨 서버 없이 계산하게 했습니다. 서버 왕복과 서버 비용이 없어지고, 경기 기록도 PC 밖으로 나가지 않습니다. 실제 랭크 경기로 다시 학습해 Windows·macOS 설치판을 공개했고, 내려받기 페이지는 GitHub Pages에 둡니다.
- [모델 학습(팀)](https://github.com/wpalswpa/lol-win-prediction) · [AWS 서버 판](https://github.com/wpalswpa/lol-pacemaker-mlops) · [앱 저장소](https://github.com/wpalswpa/lol-pacemaker)

### 3. [우리 아이 미술관: 아이 그림을 움직이는 작품으로 바꿔 거는 3D 미술관](https://github.com/wpalswpa/kids-art-museum-serving-evidence)

`TypeScript` `비동기 작업 큐` `Docker Compose` `CI`

보호자가 아이 그림을 올리면 AI가 움직이는 작품으로 바꿔 3D 미술관에 겁니다. 4인 팀 서비스에서 저는 서버·작업 처리·자동 검사를 맡았고, 그 처리 규칙을 개인 공개 재현으로 다시 만들었습니다.

- **기다림:** 변환에 최대 7분이 걸려, 올리는 즉시 원본 그림을 먼저 겁니다. AI 결과는 보호자가 확인하면 바꿔 겁니다.
- **실패 처리:** 그림 문제는 다시 돌리지 않고, 서버 문제만 세 번까지 시도합니다. 서버 오류 10건을 일부러 넣었을 때 그림 문제로 잘못 기록된 건은 없었습니다.
- [공개 재현](https://github.com/wpalswpa/kids-art-museum-serving-evidence) · [팀 저장소](https://github.com/kids-gallery/uri-gallery)

### 4. [상담 음성 전사와 LLM 우울 위험 분류: 학술대회 발표 연구](https://github.com/wpalswpa/stt-llm-depression-screening)

`Whisper` `LLM 분류` `평가 검증`

상담 음성으로 우울 위험을 미리 가려낼 수 있는지 본 비임상 연구입니다. 2025 한국통신학회 하계종합학술발표회에서 제1저자로 발표했습니다.

- **연구:** 상담 음성 5,000건(우울·비우울 각 2,500건)을 Whisper로 글로 옮기고, GPT-3.5-turbo와 GPT-4o로 우울 위험을 분류했습니다. GPT-4o는 정밀도 0.82로 잘못 짚는 일이 적었지만, 재현율 0.19로 실제 우울을 많이 놓쳤습니다.
- **발표 뒤 오류 분석:** 평가 코드를 다시 점검해, 전사가 비면 오류율 평균에서 빠지고 정답 파일의 첫 구간만 읽던 처리를 확인했습니다. 저장된 전사 4,999건으로 다시 계산해, 고치기 전후 값이 같아 발표 결과에는 영향이 없음을 확인했습니다.
- **모델 크기 재확인:** 가장 작은 모델(tiny)로 시작했지만 전사 오류가 눈에 띄었습니다. 공개 낭독 음성 457문장으로 크기를 비교하니 단어 오류율이 tiny 0.592, small 0.389, large-v3 0.316이었고, 전사 시간까지 보면 small이 알맞았습니다.
- **배운 것:** 평균 수치 하나로는 빠진 사례도, 놓친 사례도 보이지 않았습니다. 그래서 이후 작업에서는 평균만 보지 않고, 무엇이 빠지고 무엇을 놓치는지를 따로 잽니다.

## 다룬 것

| 영역 | 도구 |
|---|---|
| 데이터·LLM | Python, PostgreSQL·pgvector, 문서 파싱, MCP, RAG, QLoRA |
| 모델·배포 | scikit-learn, PyTorch, ONNX Runtime, Whisper, GitHub Actions, AWS Lightsail, Docker Compose |
| 서비스 | FastAPI, TypeScript, Express, OpenAPI, Playwright, pytest |
