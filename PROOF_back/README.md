# PROOF 백엔드

> 채용공고의 요건과 내 자료를 비교해 근거와 매칭률을 보여 주는 취업 준비 플랫폼, PROOF의 **Spring Boot 서버**입니다.

로그인과 권한, 공고, 자료, 지원 내역을 맡습니다. 문서 처리와 AI 분석은 [AI 서버](../PROOF_python/README.md)에 맡기고 결과를 받아 저장합니다.
서비스 전체 소개와 화면은 [프로젝트 README](../README.md)에 있습니다.

**개발 기간** 2026.11.26 ~ 2026.12.28

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어와 프레임워크 | Java 17, Spring Boot 4.2.0 (Web MVC, Data JPA, Security, Validation) |
| 인증 | JWT (jjwt 0.12.6), OAuth2 소셜 로그인, 이메일 인증 |
| 데이터 | PostgreSQL + pgvector, Redis 7 |
| 운영 | Actuator, Prometheus, Grafana |
| 알림 | Firebase FCM, 메일 |
| 도구 | Gradle, Lombok, Docker Compose |

## 맡은 일

| 사용자 | 기능 |
|---|---|
| 개인 회원 | 자료 등록과 버전 관리, 경험 공간, 공고 추천과 요건 매칭, 자소서 첨삭, 지원, 모의 면접 |
| 기업 회원 | 공고 등록, 수정, 마감, 지원자 목록과 지원서 검토 |
| 관리자 | 기업 승인, 신고 처리, 이탈 위험 회원 확인, 푸시 발송, 서버 상태 확인 |

- 자료와 공고는 저장이 확정된 뒤 별도 스레드에서 분석합니다. 동시에 2건씩 처리하고 50건까지 기다립니다.
- 지원하면 그 시점의 공고, 자료 버전, 분석 결과를 고정합니다. 자료를 고쳐도 제출한 매칭률은 바뀌지 않습니다.
- 매칭률은 충족 1점, 보완 필요 0.5점, 누락 0점으로 계산하고 필수 요건은 2배로 셉니다. 계산은 AI 서버가 합니다.
- 암호화 키를 설정하면 올린 파일을 AES-256-GCM으로 암호화해 저장합니다.

## 패키지 구조

`src/main/java/com/proof/` 아래를 기능별로 나눴습니다.

| 패키지 | 담당 기능 |
|---|---|
| `user` | 회원가입, 로그인, 소셜 로그인, 이메일 인증, 행동 로그, 이탈 위험 회원 |
| `company` | 기업 가입, 사업자 확인, 관리자 승인과 반려 |
| `posting` | 공고 등록, 수정, 마감, 파일에서 공고 내용 읽기, 관심 공고 |
| `document` | 자료 등록, 버전 관리, 임베딩 요청 |
| `experience` | 경험 공간 |
| `recommendation` | 공고 추천 |
| `analysis` | 공고와 자료의 요건별 비교 |
| `coverletter` | 자소서 첨삭과 결과 저장 |
| `application` | 지원서 제출, 기업의 지원서 검토 |
| `interview` | AI 모의 면접, 진행 상태 전달(SSE) |
| `chatbot` | 챗봇이 고른 작업을 권한 확인 후 실행 |
| `report` | 신고 접수와 처리 |
| `notification` | 푸시 기기 등록, 푸시 발송, 마감 알림 |
| `global` | 공통 응답과 예외, 설정, 보안, 파일 암호화, 임시 저장소(Redis 또는 메모리) |

## 데이터베이스

- 스키마: [`pgSchema.sql`](src/main/resources/db/pgSchema.sql) (테이블 27개)
- 시연용 데이터: [`sample-data.sql`](src/main/resources/db/sample-data.sql)
- 테이블은 SQL 파일로 만들고, JPA는 `ddl-auto=validate`로 Entity와 맞는지 검사만 합니다.

| 영역 | 테이블 |
|---|---|
| 회원과 기업 | `users`, `companies`, `social_accounts` |
| 공고 | `postings`, `requirements`, `bookmarks` |
| 자료와 경험 | `documents`, `document_versions`, `chunks`, `experience_spaces` |
| 분석 | `recommendations`, `analyses`, `requirement_results`, `evidences` |
| 자소서 첨삭 | `cover_letter_feedbacks`, `revision_suggestions` |
| 모의 면접 | `interview_questions`, `mock_interviews`, `mock_interview_turns` |
| 지원과 운영 | `applications`, `reports`, `push_tokens` |
| 이탈 예측 | `user_activity_logs`, `churn_scores`, `churn_models`, `churn_train_rows`, `churn_retrain_runs` |

핵심 테이블의 관계는 [ERD](../docs/images/erd.png)에서 볼 수 있습니다.

## 실행 방법

**준비물**: JDK 17, Docker Desktop

### 1. PostgreSQL과 Redis 켜기

처음 한 번만 PostgreSQL 컨테이너를 만듭니다. 다음부터는 `docker start pgvector-db`로 켭니다.

```bash
docker run -d --name pgvector-db -e POSTGRES_USER=root -e POSTGRES_PASSWORD=<DB 비밀번호> -e POSTGRES_DB=proof -p 127.0.0.1:5432:5432 pgvector/pgvector:0.8.7-pg19-trixie
docker compose up -d redis
```

### 2. 설정 파일 만들기

`src/main/resources/application-local.properties.example`을 같은 폴더에 `application-local.properties`로 복사하고 값을 채웁니다.

| 항목 | 값 |
|---|---|
| `spring.datasource.password` | 위에서 정한 DB 비밀번호 |
| `jwt.secret` | `openssl rand -base64 32`로 만든 값 |
| `proof.store` | `redis`. Redis 없이 켜려면 `memory` |
| `spring.sql.init.mode` | 처음 켤 때만 `always` |

> [!WARNING]
> `always`로 켜면 기존 테이블을 지우고 새로 만듭니다. 데이터를 남기려면 처음 한 번 켠 뒤 `never`로 바꾸세요.
> 반대로 빈 DB에서 `never`로 켜면 테이블이 없어 `Schema validation: missing table` 오류가 납니다.

### 3. 서버 켜기

```bash
./gradlew bootRun        # Windows: .\gradlew.bat bootRun
```

http://localhost:8080 에서 실행됩니다. AI 기능까지 쓰려면 AI 서버도 켜야 합니다.

### 4. 테스트

```bash
./gradlew test
```

### 선택 설정

아래 값은 없어도 서버가 켜지고, 해당 기능만 동작하지 않거나 줄어듭니다.

| 환경 변수 | 용도 | 없을 때 |
|---|---|---|
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | 구글 로그인 | 구글 로그인 불가 |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | 깃허브 로그인 | 깃허브 로그인 불가 |
| `MAIL_HOST`, `MAIL_USERNAME`, `MAIL_PASSWORD` | 인증 메일 | 인증번호를 서버 로그에만 표시 |
| `NTS_SERVICE_KEY` | 사업자 진위확인 | 확인 없이 승인 대기로 접수 |
| `FCM_CREDENTIALS_PATH` | 앱 푸시 | 보내지 않고 로그만 남김 |
| `INTERNAL_API_KEY` | AI 서버 호출 키 | 키 없이 호출 (AI 서버와 같은 값이어야 함) |

### 서버 상태 화면

```bash
docker compose up -d prometheus grafana
```

Prometheus는 http://localhost:9090 , Grafana는 http://localhost:3000 에서 볼 수 있습니다. 관리자 화면의 "서버 상태"에도 같은 그래프가 나옵니다.
