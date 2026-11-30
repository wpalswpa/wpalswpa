# 이제민

**모델 점수에서 멈추지 않고, 쓰는 사람이 그 답을 믿어도 되는지까지 재는 개발자입니다.**

AI가 자료를 어떤 순서로 얼마나 읽을지 도구로 정하고, 그 답이 원본과 맞는지 잽니다. 모델은 ONNX 파일로 바꿔 앱과 AWS 서버에 배포하고, 기준을 넘는 모델만 교체되게 합니다.

## 대표 작업

### 1. [피넛: AI가 보험 약관을 찾아 읽는 조회 도구](https://github.com/wpalswpa/pnut-rag-evidence)

`MCP` `RAG` `문서 파싱` `QLoRA` `PostgreSQL`

보험 가입자의 보장 질문에 약관 근거를 찾아 답하는 개인 서비스입니다. 약관 하나는 천 쪽을 넘기도 해서, 통째로 AI에게 주면 다른 상품 내용이 섞이고 분량도 넘칩니다.

- **조회 도구(MCP):** AI가 약관 고르기 → 목차 보기 → 조항 찾기 → 원문 읽기 네 단계로 필요한 조항만 꺼내 읽게 했습니다. 1,344쪽 약관에서 네 번 호출로 10,704자(원문의 0.3%)만 읽고 지급 조항에 닿았습니다.
- **원문 읽기:** 기존 추출기는 약관 속 표를 하나도 읽지 못했습니다. 글자와 표를 따로 읽게 바꿔, 규칙을 만들 때 쓰지 않은 20쪽의 표 칸 285개를 모두 바르게 읽었습니다.
- **답 검증:** 답변 모델은 형식 검사를 94% 통과했지만, 답에 적은 특약 이름·쪽 번호 일부가 약관에 없었습니다. 이 대조를 채점 기준으로 삼아 모델과 학습 예시를 바꿔 21.3%를 4.8%로 줄였습니다.
- [실제 호출 기록](https://github.com/wpalswpa/pnut-rag-evidence/blob/main/docs/mcp.md) · [답의 근거 대조](https://github.com/wpalswpa/pnut-rag-evidence/blob/main/docs/answer-check.md)

### 2. [페이스메이커: 리그 오브 레전드 승률 코치](https://github.com/wpalswpa/lol-pacemaker/releases/tag/v0.2.2)

`ML` `ONNX` `MLOps` `데스크톱 앱`

경기 중에 이길 확률과 다음 행동을 띄워 주는 데스크톱 앱입니다. 모델 학습은 4인 팀으로, 이후 교체 관문과 앱은 개인으로 진행했습니다.

- **모델 선택(팀):** 경기 9,879판으로 모델 8종을 비교했습니다. 정확도가 비슷한 두 모델 중, 확률을 극단으로 몰지 않는 로지스틱 회귀를 골랐습니다(극단 확률 경기 4.9% 대 63.6%).
- **ONNX 교체 관문:** 새 모델은 단순 규칙보다 확률 오차가 작고, ONNX로 바꾼 뒤 결과 차이가 0.0001 이하일 때만 올라갑니다. 이 기준으로 코드를 다시 배포하지 않고 모델을 바꿨고, 과적합한 딥러닝은 막았습니다.
- **앱:** 실제 랭크 경기로 다시 학습한 ONNX 모델을 서버 없이 앱 안에서 바로 계산합니다. Windows·macOS 설치판으로 공개했습니다.
- [모델 학습(팀)](https://github.com/wpalswpa/lol-win-prediction) · [교체 관문(MLOps)](https://github.com/wpalswpa/lol-pacemaker-mlops) · [앱 저장소](https://github.com/wpalswpa/lol-pacemaker)

### 3. [우리 아이 미술관: 아이 그림을 움직이는 작품으로 바꿔 거는 3D 미술관](https://github.com/wpalswpa/kids-art-museum-serving-evidence)

`TypeScript` `비동기 작업 큐` `Docker Compose` `CI`

보호자가 아이 그림을 올리면 AI가 움직이는 작품으로 바꿔 3D 미술관에 겁니다. 4인 팀 서비스에서 저는 서버·작업 처리·자동 검사를 맡았고, 그 처리 규칙을 개인 공개 재현으로 다시 만들었습니다.

- **기다림:** 변환에 최대 7분이 걸려, 올리는 즉시 원본 그림을 먼저 겁니다. AI 결과는 보호자가 확인하면 바꿔 겁니다.
- **실패 처리:** 그림 문제는 다시 돌리지 않고, 서버 문제만 세 번까지 시도합니다. 서버 오류 10건을 일부러 넣었을 때 그림 문제로 잘못 기록된 건은 없었습니다.
- [공개 재현](https://github.com/wpalswpa/kids-art-museum-serving-evidence) · [팀 저장소](https://github.com/kids-gallery/uri-gallery)

### 4. [AWS 모델 배포 실습: 모델 교체와 되돌리기](https://github.com/wpalswpa/eta-mini-aws)

`AWS Lightsail` `S3 버킷` `GitHub Actions` `ONNX`

MLOps 과정의 배달 도착 시간 예측 실습 서비스(가상 데이터)에 AWS 배포와 모델 교체 흐름을 붙였습니다.

- **배포:** AWS Lightsail 서버에 Docker Compose로 서비스를 띄우고, 서버 안의 GitHub Actions 러너가 배포합니다.
- **모델 교체:** 다시 학습하고 품질 관문을 넘으면 ONNX로 바꿉니다. 원본과 ONNX, Go·Rust 서버가 같은 답을 내야 새 버전으로 올라갑니다.
- **되돌리기:** 모델 버전은 버킷에 한 번 올리면 고치지 않고, 지금 쓰는 판은 포인터 파일 하나가 가리킵니다. 그래서 이미지는 그대로 두고 옛 판으로 바로 되돌릴 수 있습니다.

## 그 밖의 작업

| 작업 | 내용 |
|---|---|
| [상담 음성 전사와 LLM 분류 평가](https://github.com/wpalswpa/stt-llm-depression-screening) | 학술대회에서 발표한 상담 음성 전사·LLM 분류 비교의 평가 코드. 빈 전사가 오류율 평균에서 빠지던 처리를 바로잡고, 공개 한국어 음성으로 Whisper 크기별 오류율과 전사 시간을 비교했습니다. 비임상 연구입니다 |
| [치매 위험 스크리닝](https://github.com/wpalswpa/dementia-screening) | 5일 교육 팀 프로젝트. 활동·수면 지표로 위험군을 나누고 데이터 누수를 점검했습니다 |

## 다룬 것

| 영역 | 도구 |
|---|---|
| LLM·에이전트 | MCP, RAG, PostgreSQL·pgvector, QLoRA, 문서 파싱 |
| 모델·배포 | scikit-learn, ONNX Runtime, GitHub Actions, AWS Lightsail·S3, Docker Compose |
| 서비스 | TypeScript, Express, OpenAPI, Playwright, pytest |
