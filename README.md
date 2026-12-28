<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="김성섭 - AI 모델을 서비스와 데이터 파이프라인까지 연결합니다">
</picture>

## 대표 프로젝트

### [김치 이물 검사 서비스](https://github.com/kimss5328-max/4_Vison) · 팀

김치 사진에서 이물을 검출하고 검사 결과를 관리하는 서비스입니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kimchi-flow-dark.svg">
  <img src="assets/kimchi-flow-light.svg" width="100%" alt="Django, Celery와 Redis, YOLO 추론, PostgreSQL, Bronze, Silver, Mart로 이어지는 처리 구조">
</picture>

- 검사 요청을 Celery 비동기 구조로 전환하고 DB를 PostgreSQL로 교체
- 데이터 레이크 Bronze·Silver를 만들고 Mart가 Silver를 읽도록 변경
- Docker Compose 서비스 구성, Prometheus·Grafana 연결

`Django` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker` `Prometheus`

### [콩잎 질병 분류 서비스](https://github.com/kimss5328-max/bean-leaves) · 개인

콩잎 사진을 각진잎반점병, 녹병, 정상으로 분류하는 서비스입니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bean-result-dark.svg">
  <img src="assets/bean-result-light.svg" width="100%" alt="새 사진 24ms, 같은 사진 재요청 2ms, 테스트 정확도 89.8%">
</picture>

- ResNet18 파인튜닝, 테스트 정확도 **89.8%** (115/128장)
- Redis 캐시로 같은 사진 재요청 시 응답 시간 **24ms → 2ms**
- 같은 모델을 동기·비동기 API로 만들어 응답 시간 비교

`PyTorch` `FastAPI` `Celery` `Redis` `PostgreSQL` `Docker`

### [SoulPaw 반려동물 추천 서비스](https://github.com/kimss5328-max/Animal_breed_AI) · 3인 팀, 졸업작품

성격 검사 결과와 거주 환경을 입력하면 반려동물을 추천하는 웹 서비스입니다.

<img src="https://raw.githubusercontent.com/kimss5328-max/Animal_breed_AI/main/docs/images/02_bigfive_result.png" width="560" alt="Big Five 성격 분석 결과로 견종을 추천한 화면">

- Flask 웹 서버, FastAPI 추론 서버 2개, Oracle DB 설계 담당
- Llama-3-8B를 LoRA로 파인튜닝하고 4bit 양자화로 RTX 4070 12GB에서 실행
- Big Five 추천은 53개 견종의 기질 점수로 품종을 고르고, LLM은 추천 이유를 설명

`Flask` `FastAPI` `Oracle` `PyTorch` `Unsloth` `LoRA`

## 기술

| 분야 | 사용 기술 |
|---|---|
| AI | PyTorch, ResNet18·Llama-3 파인튜닝 |
| 백엔드 | Python, FastAPI, Django, Flask, Celery |
| 데이터 | PostgreSQL, Oracle, Redis |
| 인프라 | Docker, Prometheus, Grafana |

## 연락처

kimss5328@gmail.com
