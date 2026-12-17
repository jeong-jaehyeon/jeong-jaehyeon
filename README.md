<div align="center">

# 정재현 (Jaehyeon Jeong)

**Backend Engineer @ NEXON** | **Production LLM & AI Native Engineering**

[![Experience](https://img.shields.io/badge/Experience-7y%203m%20(Backend%205y%2011m)-1c1917?style=for-the-badge)](https://github.com/jeong-jaehyeon)
[![Role](https://img.shields.io/badge/Role-API%20Core%20Owner%20%26%20Sub--Lead-b45309?style=for-the-badge)](https://github.com/jeong-jaehyeon)
[![Focus](https://img.shields.io/badge/Focus-Distributed%20Systems%20%26%20LLM%20Agents-1c1917?style=for-the-badge)](https://github.com/jeong-jaehyeon)
[![Email](https://img.shields.io/badge/wolgus104@naver.com-b45309?style=for-the-badge&logo=gmail&logoColor=white)](mailto:wolgus104@naver.com)

</div>

---

넥슨코리아 전사 66개 부서가 쓰는 게임 빌드, 배포, 테스트 자동화 플랫폼(**TOVICE**)의 핵심 API 서버(도메인 44개, 엔드포인트 169개, 모델 66개)를 최다 기여자(커밋 36.7%)로 설계하고 운영하고 있습니다.

추측 대신 지표와 로그로 병목을 찾고 운영 전에 장애 훈련으로 깨질 지점을 먼저 드러냅니다. AI 코딩 에이전트를 팀 워크플로우에 정착시키고 출력 검증과 가드레일을 갖춘 프로덕션 LLM 기능을 운영에 올리는 일에 집중하고 있습니다.

## 10-Second Impact Snapshot

| 영역 | 핵심 성과 (실측 운영 기준) |
| --- | --- |
| **프로덕션 LLM 에이전트** | 대용량 실패 로그(중앙값 4.4MB, 상위 10% 약 13만 줄) 전건 자동 분석, 요약 중앙값 **149초**, 운영팀 밖 열람률 **81%**, 건당 평균 **$0.51** |
| **무중단 전환과 장애 격리** | 단일 EC2 레거시를 **k3s 2노드, ElastiCache(Multi-AZ), Kafka, Terraform**으로 무중단 배포 전환 / 장애 훈련 **124항목**으로 결함 **41커밋** 수정, 8시간 부하 시험 **168,241건 실패 0**, 리더 인계 **24초 안** |
| **API 성능과 실시간 계층** | 조회 API P95 **450ms에서 212ms**, 빌드 생성 서버 처리 **2초에서 68ms**, 브랜치 대기 P50 **2.66초에서 1.06초** / Socket.IO 전환으로 API 호출 **약 95% 감소** |
| **정합성과 플랫폼 개방** | DB 영속 큐 정합성 검사로 상태 고착 **75건 자동 복구**, 러너 보고 **99.94%** 5초 안 반영 / PAT 오픈 API(계열사 QA 앱 **11일 배포**), **Kotlin(JDK 17)** IntelliJ 플러그인 단독 개발(테스트 **202개**) |
| **AI Native 팀과 품질** | 멀티 에이전트 코드 리뷰 도구([`agora`](https://github.com/jeong-jaehyeon/agora)) 단독 제작 / 5개 저장소 `CLAUDE.md` 등 문서 **46개** / RDS Blue/Green 무중단 업그레이드(**약 40초**) / 서버 단위 테스트 **1,202개**(본인 516개) |

## Production Architecture (TOVICE)

```mermaid
flowchart LR
  subgraph Channels["실행 채널 (PAT / Session / Socket Mode)"]
    WEB["React Web"]
    IDE["Kotlin IntelliJ Plugin"]
    BOT["Slack Bot & Open API"]
  end

  subgraph Core["AWS Kubernetes (k3s 2-Node, NLB)"]
    API1["API Pod 1 (Leader)"]
    API2["API Pod 2 (Standby)"]
  end

  subgraph State["상태와 메시징"]
    DB["RDS MariaDB 10.11\n(영속 큐 / 조건부 UPDATE)"]
    REDIS["ElastiCache Redis Multi-AZ\n(리더 선출 / Socket.IO 어댑터)"]
    KAFKA["Kafka\n(러너 보고 전송 / DLQ)"]
  end

  subgraph Runners["빌드 머신 & AI 분석"]
    RUNNER["Jenkins Bridge Runner\n(로컬 영속 큐 / 멱등 보고)"]
    LLM["Claude Code Agent\n(조회 전용 도구 / 출력 검증기)"]
    BEDROCK["AWS Bedrock\n(사내 계정 경계)"]
  end

  WEB --> Core
  IDE --> Core
  BOT --> Core
  Core <--> DB
  Core <--> REDIS
  RUNNER --> KAFKA --> Core
  RUNNER -. "브로커 장애 폴백" .-> Core
  RUNNER --> LLM --> BEDROCK
  LLM -- "검증된 JSON만 전송" --> Core
```

## Production Problems, Proven in Public Code

사내 운영에서 부딪힌 아키텍처와 AI 검증 문제를 공개 저장소에서 직접 재현하고 코드로 검증했습니다.

| 운영에서 만난 문제 | 해결 접근 | 공개 코드 |
| --- | --- | --- |
| AI 모델 하나에 리뷰를 맡기면 오탐과 누락이 발생 | Claude, Gemini, Copilot 병렬 리뷰 후 중재자가 합의와 충돌을 나누고 오탐을 재검증 | [`agora`](https://github.com/jeong-jaehyeon/agora) |
| 프로덕션 LLM의 민감정보 유출, 인젝션, 스키마 깨짐 | 마스킹, 인젝션 방어, 출력 스키마 재검증, 토큰 비용 추적 4대 안전장치 구현 | [`llm-guardrails-demo`](https://github.com/jeong-jaehyeon/llm-guardrails-demo) |
| 다중 서버에서 비동기 작업 큐 선점 경합과 이중 실행 | Spring Boot 3, JPA 낙관적 락, Redis 분산 락, Testcontainers로 8스레드 경합 검증 | [`job-orchestrator`](https://github.com/jeong-jaehyeon/job-orchestrator) |
| 서버를 2대로 늘리면 WebSocket 브로드캐스트가 끊김 | 다중 인스턴스 브로드캐스트 실패 재현과 Socket.IO Redis Adapter(Pub/Sub) 복구 | [`redis-adapter-scaleout`](https://github.com/jeong-jaehyeon/redis-adapter-scaleout) |
| 실시간 상태 동기화 프로토콜 트레이드오프 검증 | 순수 WebSocket과 Socket.IO를 동일 기능으로 구현해 벤치마크와 테스트 비교 | [`socket-vs-ws`](https://github.com/jeong-jaehyeon/socket-vs-ws) |
| 풀스택 REST API와 React 클라이언트 연동 구조 | Express, TypeScript, MariaDB, Sequelize API 서버와 React + Vite 웹 클라이언트 | [`stock-server`](https://github.com/jeong-jaehyeon/stock-server) / [`stock-client`](https://github.com/jeong-jaehyeon/stock-client) |

## How I Work

1. **추측 전에 계측합니다.** "느리다"는 체감에 부하 기준선과 지연 분해부터 붙여 서버 처리(22ms)와 외부 대기(GitLab 브랜치 조회)를 갈라낸 뒤 정확한 병목만 고쳤습니다.
2. **운영 전에 먼저 깨뜨려 봅니다.** k3s 전환 전 dev와 test에서 124개 장애 훈련을 돌려 요청 실패가 0건이던 Redis 자동 복구안의 split-brain을 재현하고 ElastiCache(Multi-AZ)로 교체했습니다.
3. **AI에게 맡기되 검증과 승인은 사람이 쥔다.** LLM 출력 검증기, 정답지 재생 채점, 5개 저장소 `CLAUDE.md`와 스킬, 릴리스 사람 승인 4곳으로 속도와 안전 경계를 함께 설계합니다.

## Tech Stack

| 구분 | 기술 |
| --- | --- |
| **Backend** | TypeScript, Node.js, Express, Socket.IO, REST API 설계와 버저닝, Event Driven Architecture |
| **RDBMS / NoSQL** | MariaDB(MySQL 계열 RDBMS), Sequelize ORM, 트랜잭션과 동시성(CAS, 행 잠금), Redis(ElastiCache), dbmate |
| **AI / LLM** | Claude Code, AWS Bedrock, 구조화 출력 검증, 출처 인용 판정, 질문 라우터, 멀티 에이전트 리뷰, Python(pytest) |
| **Infra / DevOps** | AWS(EC2, RDS, ElastiCache, NLB, S3, IAM, SSM, KMS, CloudWatch), Kubernetes(k3s), Docker, Kafka, Terraform, GitLab CI/CD, OpenSearch |
| **JVM / Test / Web** | Kotlin(JDK 17, Gradle, IntelliJ Platform), Java(JUnit), Spring Boot 3(전이 학습), vitest, React 18 |

<details>
<summary><b>상세 프로젝트 타임라인 펼쳐보기 (2019.09 ~ 현재)</b></summary>

- **2026.10 ~ 2026.11 | 서버 이중화, 무중단 DB 업그레이드, 장애 격리**
  - AWS 위 Kubernetes(k3s) 2노드, NLB, ElastiCache Redis(Multi-AZ), Kafka, Terraform(모듈 8개 신규, 기존 12건 import) 전환 주도
  - 운영 RDS MariaDB 10.6에서 10.11 Blue/Green 무중단 업그레이드 완수(전환 약 40초, 서버 재시작 없음)
  - 코드 리뷰 기반 dbmate 스키마 마이그레이션과 서버 단위 테스트(vitest) 1,202개(본인 516개) 구축
- **2026.06 ~ 2026.09 | LLM 빌드 실패 분석 에이전트와 AI Native 팀 체계**
  - v1(Bedrock AgentCore) 데이터 경계 한계로 폐기 후 빌드 머신 실행 v2 공동 개발(결과 검증기, 질문 라우터, 골든 하네스, pytest 137개 주도)
  - 멀티 에이전트 코드 리뷰 도구 `agora` 단독 제작 및 5개 저장소 에이전트 문서 46개 정착
- **2025 ~ 2026 | 플랫폼 개방과 Kotlin IntelliJ 플러그인**
  - PAT(SHA-256 해시, 만료, soft revoke) 오픈 API와 경로 화이트리스트 권한(scope) 체계 구축
  - Kotlin(JDK 17, Gradle) IntelliJ Platform 플러그인 단독 개발(본체 4,286줄, 테스트 202개)과 S3 자동 업데이트 배포
- **2023 ~ 2026 | 실시간 상태 동기화, DB 영속 큐 자가 복구, API 성능 최적화**
  - HTTP 1초 폴링을 Socket.IO로 전환해 API 호출 약 95% 감소, 서버 CPU 40%에서 15% 개선
  - DB 영속 큐 60초 정합성 검사 도입으로 상태 고착 75건 자동 복구 및 이중 배정 차단
- **2019.09 ~ 2021.08 | 테스트 자동화 개발과 SDK 배포 QA 파이프라인**
  - Appium(Java, JUnit) 기반 모바일 SDK 자동화 테스트 개발, SDK 배포 QA용 샘플앱 빌드 CI/CD, iOS/Android/Unity/Unreal 검증(완료 티켓 75건)

</details>
