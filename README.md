# 안녕하세요, 정재현입니다

**Backend Engineer @ NEXON (총 경력 7년 3개월, 백엔드 5년 11개월, 유닛 부리더)**

넥슨코리아 전사 66개 부서가 쓰는 게임 빌드, 배포, 테스트 자동화 플랫폼(TOVICE)의 핵심 API 서버(도메인 44개, 엔드포인트 169개, 모델 66개)를 최다 기여자(커밋 36.7%)로 설계하고 운영하고 있습니다.

추측 대신 지표와 로그로 병목을 먼저 찾고 장애 훈련으로 깨질 지점을 미리 검증하는 방식으로 일합니다. 최근에는 AI 코딩 에이전트를 팀 개발 워크플로우에 정착시키고 출력 검증과 가드레일을 갖춘 프로덕션 LLM 기능을 운영에 올리는 일에 집중하고 있습니다.

## 주요 운영 성과

- **프로덕션 LLM 빌드 실패 분석 (2026.09, v1 설계 주도, v2 공동 개발)**
  - 데이터 경계 한계로 클라우드 v1을 폐기하고 빌드 머신 실행 v2 전환을 주도했습니다(사내 AWS Bedrock 호출, 서버는 검증된 결과 JSON만 수신).
  - 결과 검증기(인용 로그 대조), 수정 재요청, 출처 인용 판정, 질문 라우터, pytest 137개를 주도 구현했습니다.
  - 대용량 실패 로그(중앙값 4.4MB, 상위 10% 약 13만 줄)를 전건 자동 분석하며 요약 중앙값 149초, 운영팀 밖 열람률 81%, 건당 평균 0.51달러로 운영 중입니다.
- **Kubernetes(k3s) 2노드 무중단 배포 전환과 장애 격리 (2026.10, 설계와 전환 주도)**
  - 단일 EC2 Docker 레거시를 AWS 위 k3s 2노드, NLB, ElastiCache Redis(Multi-AZ), Kafka, IaC(Terraform)로 이중화해 무중단 배포로 전환했습니다.
  - 장애 훈련과 시험 124개 항목으로 결함 41개 커밋을 수정했고 8시간 연속 부하 시험 168,241건(P99 0.27초)과 롤링 배포 52,000건 실패 0, 리더 인계 24초 안을 검증했습니다.
- **조회 API 성능 최적화와 데이터 정합성**
  - 부하 기준선과 지연 분해로 결과 목록 API P95를 450ms에서 212ms로, 빌드 생성 서버 처리를 약 2초에서 68ms로, 브랜치 대기 P50을 2.66초에서 1.06초로 단축했습니다.
  - HTTP 폴링을 Socket.IO로 전환해 API 호출 약 95%를 줄였고 조건부 UPDATE 기반 DB 영속 큐에 60초 정합성 검사를 추가해 상태 고착 75건을 자동 복구했습니다.
- **플랫폼 개방과 Kotlin(JVM) 플러그인 단독 개발**
  - 웹 전용이던 플랫폼에 PAT 오픈 API와 경로 화이트리스트 권한(scope) 체계를 구축해 계열사 QA 앱 조회 권한을 요청 11일 만에 배포했습니다.
  - Kotlin(JDK 17, JVM, Gradle)으로 IntelliJ Platform 플러그인을 단독 개발(본체 4,286줄, 테스트 202개)하고 외부 API 계약을 동결했습니다.
- **AI Native 팀 체계와 운영 자동화**
  - 유닛 전원 Claude Code 도입을 이끌고 멀티 에이전트 코드 리뷰 도구([`agora`](https://github.com/jeong-jaehyeon/agora))를 단독 제작해 팀 리뷰에 적용했습니다.
  - 팀과 함께 5개 저장소에 `CLAUDE.md` 등 에이전트 문서 46개와 배포, DB 마이그레이션 스킬을 정착시켰습니다.
  - 운영 RDS MariaDB 10.6에서 10.11 Blue/Green 무중단 업그레이드(전환 약 40초)와 서버 단위 테스트(vitest) 1,202개(본인 516개)를 구축했습니다.

## Tech Stack

| 구분 | 기술 |
| --- | --- |
| **Backend** | TypeScript, Node.js, Express, Socket.IO, REST API 설계와 버저닝, 비동기 작업 큐 |
| **RDBMS / NoSQL** | MariaDB(MySQL 계열 RDBMS), Sequelize ORM, 트랜잭션과 동시성(CAS, 행 잠금), Redis(ElastiCache), dbmate |
| **AI / LLM** | Claude Code, AWS Bedrock, 출력 스키마 검증, 출처 인용 판정, 질문 라우터, 멀티 에이전트 리뷰, Python(pytest) |
| **Infra / DevOps** | AWS(EC2, RDS, ElastiCache, NLB, S3, IAM, SSM, KMS, CloudWatch), Kubernetes(k3s), Docker, Kafka, Terraform, GitLab CI/CD, OpenSearch |
| **JVM / Test / Web** | Kotlin(JDK 17, Gradle, IntelliJ Platform), Java(JUnit), Spring Boot 3(전이 학습), vitest, React 18 |

## 대표 공개 프로젝트

- [`agora`](https://github.com/jeong-jaehyeon/agora) — Claude, Gemini, Copilot 병렬 리뷰와 합의 오탐 재검증을 수행하는 멀티 에이전트 코드 리뷰 오케스트레이터
- [`llm-guardrails-demo`](https://github.com/jeong-jaehyeon/llm-guardrails-demo) — 프로덕션 LLM 통합의 4대 안전장치(마스킹, 인젝션 방어, 출력 재검증, 비용 추적) 데모
- [`job-orchestrator`](https://github.com/jeong-jaehyeon/job-orchestrator) — Spring Boot 3, JPA 낙관적 락, Redis 분산 락, Testcontainers로 8스레드 동시 선점 경합을 실DB에서 검증한 분산 작업 오케스트레이터
- [`socket-vs-ws`](https://github.com/jeong-jaehyeon/socket-vs-ws) — 순수 WebSocket과 Socket.IO를 같은 기능으로 구현하고 벤치마크와 테스트로 비교한 데모
- [`redis-adapter-scaleout`](https://github.com/jeong-jaehyeon/redis-adapter-scaleout) — 다중 인스턴스 환경에서 실시간 브로드캐스트가 깨지는 이유와 Redis Adapter(Pub/Sub) 기반 복구 데모
- [`stock-server`](https://github.com/jeong-jaehyeon/stock-server) / [`stock-client`](https://github.com/jeong-jaehyeon/stock-client) — Express, Sequelize REST API와 React 클라이언트

## Contact

[![Email](https://img.shields.io/badge/wolgus104@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:wolgus104@naver.com)
