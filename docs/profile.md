# 공개 프로필 구성

2026-11-30에 지원 서류(이력서·포트폴리오) 기준으로 다시 정했다.

## 이루려는 것

서류를 보고 들어온 면접관이 첫 화면에서 세 가지를 바로 본다.

1. 어떤 개발자인지(서류와 같은 한 줄).
2. 대표 작업 셋과 각 작업의 판단·결과.
3. 각 주장을 확인할 공개 저장소.

## 구성

| 순서 | 항목 | 태그 | 근거 저장소 |
|---|---|---|---|
| 1 | 피넛: AI가 보험 약관을 찾아 읽는 조회 도구 | MCP · RAG · 문서 파싱 · QLoRA · PostgreSQL | `pnut-rag-evidence` |
| 2 | 페이스메이커: 모델 학습(팀) → ONNX 교체 관문 → 데스크톱 앱(개인) | ML · ONNX · MLOps · 데스크톱 앱 | `lol-win-prediction`, `lol-pacemaker-mlops`, `lol-pacemaker` 릴리스 |
| 3 | 우리 아이 미술관: 아이 그림을 움직이는 작품으로 바꿔 거는 3D 미술관 | TypeScript · 비동기 작업 큐 · Docker Compose · CI | `kids-art-museum-serving-evidence`, 팀 저장소 |
| 4 | AWS 모델 배포 실습: Lightsail 배포와 ONNX 모델 교체·되돌리기 | AWS Lightsail · S3 버킷 · GitHub Actions · ONNX | `eta-mini-aws` |
| 그 밖 | 상담 음성 전사·LLM 분류 평가(학술대회 발표), 치매 위험 스크리닝 | | 각 저장소 |

- 첫 줄은 서류와 같다: "모델 점수에서 멈추지 않고, 쓰는 사람이 그 답을 믿어도 되는지까지 재는 개발자입니다."
- ONNX와 AWS 배포 경험이 묻히지 않게 둘째 줄과 4번 항목에서 드러낸다(사용자 11/30 "onnx나 aws 경험이 묻히는데").
- 수치는 작업별 원천 기록과 지원 서류에 쓴 값만 쓰고, 각 근거 저장소의 기록과 맞춘다.
- 문장은 서류 규칙을 따른다: 한 문장에 사실 하나, 처음 보는 말은 풀어 쓴다.
- 작품 제목은 그 작품이 무엇인지를 말한다(목표나 '-게'로 끝나는 구호로 쓰지 않는다, 사용자 11/30). 한 일과 결과는 아래 불릿에 쓴다.

## 쓰지 않는 것

- 서비스의 옛 이름, PassFinder·트루핏.
- AI 코딩 도구 사용 문구와 '직접 구현'.
- 내부 말(원본 액자, 낮춤, 판본, 결과 미도달).
- 인적사항·학력·경력·자격·교육, 회사 이름.
- 사업 쪽 주소.

## 고정 저장소(사용자가 화면에서 직접 고정)

`pnut-rag-evidence` → `lol-pacemaker` → `lol-pacemaker-mlops` → `kids-art-museum-serving-evidence` → `eta-mini-aws` → `lol-win-prediction`. GitHub에는 고정을 바꾸는 공개 API가 없어 프로필의 'Customize your pins'에서 바꾼다.

## 완료 기준

- README의 모든 github.com 링크가 로그인 없이 열린다(링크 검사 Actions 통과 뒤 병합).
- 옛 이름과 AI 코딩 도구 문구가 0건이다.
- 저장소 설명(description)이 위 순서·이름과 맞는다.
