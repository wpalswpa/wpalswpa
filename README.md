# 이제민

**모델 점수에서 멈추지 않고, 쓰는 사람이 그 답을 믿어도 되는지까지 재는 개발자입니다.**

## 대표 작업

### 1. [피넛(pnut) · CoreShell: 일상어로 놓치기 쉬운 보험 담보와 약관 원문을 찾는 서비스](https://github.com/wpalswpa/pnut)

`Python` `FastAPI` `PostgreSQL·pgvector` `RAG·온톨로지` `모델 증류·학습` `AWS·GCP` `Docker·Kubernetes·MLflow`

보험 가입자가 일상어로 사고·치료 상황을 적으면 놓치기 쉬운 담보, 약관 원문 조항·쪽수, 병원 서류, 유사 분쟁사례를 단정 없이 안내하는 비로그인 오픈 베타 서비스입니다. 데이터 수집과 DB 설계부터 온톨로지·RAG·모델 학습·클라우드·무중단 배포·운영까지 전 과정을 직접 구축했습니다.

- **데이터 엔지니어링·DB 단일화(AWS PostgreSQL):** 보험사 19곳 공식 공시실 약관 758,031조항과 분쟁사례 733건을 중복 해시 제거 후 적재했습니다. 51,621개 특약 3-Way 실측에서 PostgreSQL 관계표(중앙값 171.86ms)가 Neo4j(1,471.97ms)보다 약 8.6배 빠르고 정답률(10/10)도 같아 PostgreSQL 단일 스택을 선택했습니다.
- **온톨로지·RAG·사실 잠금(CoreShell):** 69,402건 특약을 3축 체계로 분류해 미분류율을 56.31%에서 8.20%로 낮췄습니다. 고유 실약관 1,000조항 Fact-Lock 평가에서 인용 일치 100%, 단정 표현 0%, 통과율 99.8%(Qwen3-14B)를 확인했습니다.
- **모델 학습·클라우드·무중단 배포(Docker·Kubernetes·MLflow·GCP):** 무누수 홀드아웃 34,200쌍 기반 2-Teacher 증류(M2-d)로 E2E 속도를 8.4배 단축(58.5ms)했습니다. 2단계 Docker 빌드와 MLflow 게이트로 기준 미달 모델(R1·R4)을 자동 차단했고, 장애 주입(R5) 후 롤백까지 클러스터 내부 요청 335건 중 비정상 응답 0건을 확인했습니다. 비식별 운영 로그는 GCP BigQuery에 일일 파티션 적재합니다.
- [오픈 베타 서비스](https://p11.axcamp.com/) · [아키텍처와 설계 판단](https://github.com/wpalswpa/pnut/blob/main/docs/ARCHITECTURE.md) · [실측 검증 리포트](https://github.com/wpalswpa/pnut/blob/main/docs/VERIFICATION.md)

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
| 데이터·RAG·온톨로지 | Python, PostgreSQL·pgvector, 문서 파싱, RAG, 온톨로지 설계, Fact-Lock, BigQuery |
| 모델·MLOps | PyTorch, QLoRA, 지식 증류, scikit-learn, ONNX Runtime, MLflow, Docker, Kubernetes, Airflow |
| 클라우드·서비스 | AWS(EC2·S3·Lightsail), GCP(Cloud Run GPU·BigQuery), FastAPI, TypeScript, GitHub Actions, Playwright, pytest |
