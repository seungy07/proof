<a id="readme-top"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="PROOF_front/src/assets/logo-white.svg" />
  <img src="PROOF_front/src/assets/logo.svg" width="360" alt="PROOF" />
</picture>

### 제출 전, 빠진 건 없는지 PROOF가 먼저 봐요

**채용공고의 요건과 내 이력서, 포트폴리오, GitHub를 하나씩 비교해<br />근거와 보완점, 매칭률을 보여 주는 취업 준비 플랫폼**

[![배포 사이트](https://img.shields.io/badge/배포_사이트-proof.p--e.kr-0F3A5C?style=for-the-badge)](https://proof.p-e.kr)

![기간](https://img.shields.io/badge/기간-2026.11.26_~_12.28-0873B0?style=flat-square)
![인원](https://img.shields.io/badge/인원-5명-0873B0?style=flat-square)
![역할](https://img.shields.io/badge/역할-팀장-0873B0?style=flat-square)

</div>

> [!NOTE]
> 5명이 함께 만든 팀 프로젝트를 개인 저장소에 모은 것입니다. 작업 기록은 팀 저장소([백엔드](https://github.com/Tapple67/PROOF_back), [프론트엔드](https://github.com/Tapple67/PROOF_front), [AI 서버](https://github.com/seungy07/PROOF_python))에 있습니다.
> 비용 문제로 서버를 내려 둔 기간에는 배포 사이트에 접속되지 않을 수 있습니다.

<img src="docs/images/home.png" width="100%" alt="PROOF 개인 회원 홈 화면" />

## 목차

1. [한눈에 보기](#한눈에-보기)
2. [왜 만들었나](#왜-만들었나)
3. [주요 기능](#주요-기능)
4. [화면](#화면)
5. [아키텍처](#아키텍처)
6. [매칭률은 이렇게 계산합니다](#매칭률은-이렇게-계산합니다)
7. [데이터베이스](#데이터베이스)
8. [트러블슈팅](#트러블슈팅)
9. [기술 결정](#기술-결정)
10. [기술 스택](#기술-스택)
11. [실행 방법](#실행-방법)
12. [폴더 구조](#폴더-구조)
13. [한계와 다음 계획](#한계와-다음-계획)

## 한눈에 보기

<table>
<tr>
<td align="center" width="25%"><h3>7.4초 → 0.03초</h3>공고 게시 응답 시간<br /><sub>요건 18개 공고, 분석은 뒤에서 진행</sub></td>
<td align="center" width="25%"><h3>78번 → 100번</h3>AI 호출 100번 중 성공<br /><sub>오류를 섞은 가짜 Gemini 서버</sub></td>
<td align="center" width="25%"><h3>83% → 94%</h3>요건 판정 정확도<br /><sub>요건 35개로 실험</sub></td>
<td align="center" width="25%"><h3>−47%</h3>임베딩 최대 메모리<br /><sub>1,844MB → 984MB</sub></td>
</tr>
</table>

앞의 두 개는 제가, 뒤의 두 개는 팀원이 맡은 작업입니다.

### 제가 맡은 일

**김승연 · 팀장 · 개인 자료와 전체 통합**

- 이력서, 포트폴리오, GitHub 자료의 등록과 버전 관리, 경험 공간
- AI 분석을 사용자의 요청에서 떼어 낸 비동기 작업 큐
- 기능마다 따로 있던 Gemini 호출을 한곳으로 모으고 재시도, 모델 전환, 동시 요청 제한 적용
- Redis 도입, Prometheus와 Grafana로 만든 서버 상태 화면
- 5명의 코드 통합과 검수

로그인과 앱, 채용공고와 모의 면접, 검색과 매칭, 챗봇 등 나머지 기능은 팀원들이 나눠 맡았습니다.

## 왜 만들었나

> **경험이 부족한 걸까, 설명이 부족한 걸까?**

공고는 "문제를 해결한 경험"을 묻는데, 이력서에는 "Spring 사용"만 남아 있는 경우가 많습니다. 근거는 포트폴리오와 GitHub에 흩어져 있어, 공고마다 직접 찾아 맞춰 봐야 합니다.

PROOF는 공고를 요건 단위로 나누고, 내 자료에서 각 요건의 근거 문장을 찾아 연결합니다. 점수만 보여 주지 않고 **왜 그렇게 판정했는지 원문으로 확인**할 수 있게 하는 데 집중했습니다.

## 주요 기능

| 사용자 | 기능 | 설명 |
|---|---|---|
| 개인 | 내 자료 | 이력서와 포트폴리오 PDF, 공개 GitHub 저장소의 README를 등록하고 버전으로 관리 |
| 개인 | 요건 매칭 | 요건마다 충족, 보완 필요, 누락을 판정하고 근거 원문과 매칭률 표시 |
| 개인 | 공고 추천 | 내 자료와 가까운 공고를 찾아 매칭률이 높은 순서로 추천 |
| 개인 | 자소서 첨삭 | 공고 요건에 맞춰 고칠 문장을 제안하고, 원문에 없는 기술 이름과 숫자는 코드로 걸러 냄 |
| 개인 | AI 모의 면접 | 준비된 질문 5,250개에서 내 경험과 가까운 질문을 골라 음성이나 글로 답변 |
| 개인 | 경험 공간 | 자료에서 뽑은 경험을 마인드맵으로 정리 |
| 기업 | 공고 등록 | 공고 파일을 첨부하면 AI가 입력 칸을 채우고, 담당자가 확인한 뒤 게시 |
| 기업 | 지원자 검토 | 제출 당시의 매칭률과 요건별 근거를 원문으로 확인 |
| 관리자 | 운영 | 기업 승인, 신고 처리, 이탈 위험 회원 확인, 서버 상태 확인 |
| 개인 · 기업 | AI 챗봇 프구리 | 대화로 공고와 지원 현황 조회. 실행은 서버가 회원 권한을 확인한 뒤 처리 |

지원하면 그 시점의 공고, 자료 버전, 분석 결과가 고정됩니다. 나중에 자료를 고쳐도 제출한 결과는 바뀌지 않습니다.

## 화면

화면에 나오는 이름과 회사는 시연용 데이터입니다.

### 개인 회원

<table>
<tr>
<td width="50%" align="center"><img src="docs/images/recommendation.png" width="100%" alt="매칭률 순서로 보여 주는 추천 공고" /><br /><b>공고 추천</b><br /><sub>고른 자료를 기준으로 매칭률이 높은 순서대로</sub></td>
<td width="50%" align="center"><img src="docs/images/cover-letter.png" width="100%" alt="원래 문장과 추천 문장을 비교하는 첨삭 결과" /><br /><b>자소서 첨삭</b><br /><sub>원래 문장과 추천 문장, 근거를 함께 표시</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/images/mock-interview.png" width="100%" alt="질문에 음성이나 글로 답하는 모의 면접" /><br /><b>AI 모의 면접</b><br /><sub>지원 당시 자료로 만든 질문에 음성이나 글로 답변</sub></td>
<td align="center"><img src="docs/images/experience-space.png" width="100%" alt="자료에서 뽑은 경험 마인드맵" /><br /><b>경험 공간</b><br /><sub>이력서, 포트폴리오, GitHub에서 뽑은 경험 정리</sub></td>
</tr>
</table>

### 기업 회원

<table>
<tr>
<td width="50%" align="center"><img src="docs/images/posting-create.png" width="100%" alt="첨부 파일로 채워진 공고 등록 화면" /><br /><b>공고 등록</b><br /><sub>이미지나 PDF 공고에서 입력 칸을 자동으로 채움</sub></td>
<td width="50%" align="center"><img src="docs/images/applicants.png" width="100%" alt="매칭률과 누락 요건이 보이는 지원자 목록" /><br /><b>지원자 목록</b><br /><sub>제출 당시 매칭률과 누락된 요건을 한눈에 확인</sub></td>
</tr>
</table>

<details>
<summary><b>관리자와 나머지 화면 펼쳐 보기</b></summary>
<br />

| 이탈 위험 회원 | 서버 상태 (Grafana) |
|:---:|:---:|
| <img src="docs/images/churn-risk.png" alt="이탈 위험 순위와 이유" /> | <img src="docs/images/server-status.png" alt="서버 상태와 응답 시간 그래프" /> |

| 관리자 대시보드 | 지원 내역 |
|:---:|:---:|
| <img src="docs/images/admin-dashboard.png" alt="승인 대기 기업과 신고 현황" /> | <img src="docs/images/applications.png" alt="제출 당시 매칭률이 남은 지원 내역" /> |

| 공고 목록 | 내 자료 |
|:---:|:---:|
| <img src="docs/images/posting-list.png" alt="조건으로 거르는 공고 목록" /> | <img src="docs/images/documents.png" alt="자료 버전 기록" /> |

| 자료 올리기 | 첫 화면 |
|:---:|:---:|
| <img src="docs/images/document-upload.png" alt="이력서, 포트폴리오, GitHub 등록 창" /> | <img src="docs/images/landing.png" width="320" alt="로그인 전 첫 화면" /> |

</details>

<p align="right"><a href="#readme-top">맨 위로</a></p>

## 아키텍처

로그인과 권한, 저장은 Spring이 맡고, 문서 처리와 AI 분석은 Python이 맡습니다. 두 서버는 PostgreSQL 하나를 함께 씁니다.

```mermaid
flowchart LR
    WEB["React 웹<br/>개인 · 기업 · 관리자"]
    APP["Flutter 앱<br/>개인 회원"]
    SPRING["Spring Boot<br/>인증 · 권한 · 공고 · 자료 · 지원<br/>비동기 분석 큐"]
    PY["FastAPI<br/>문서 추출 · 임베딩 · 매칭<br/>첨삭 · 챗봇 · 모의 면접"]
    DB[("PostgreSQL<br/>+ pgvector")]
    REDIS[("Redis<br/>로그인 토큰 · 인증번호")]
    GEMINI["Gemini API"]
    MON["Prometheus → Grafana"]

    WEB -->|"REST · JWT"| SPRING
    APP -->|"REST · JWT"| SPRING
    SPRING -->|"내부 API 키"| PY
    SPRING --> DB
    SPRING --> REDIS
    PY --> DB
    PY --> GEMINI
    MON -.->|"10초마다 수집"| SPRING
    MON -.->|"10초마다 수집"| PY
```

Flutter 앱의 코드는 이 저장소에 들어 있지 않습니다.

### 자료를 올리면 생기는 일

```mermaid
sequenceDiagram
    actor U as 사용자
    participant S as Spring
    participant Q as 분석 스레드
    participant P as FastAPI
    participant D as PostgreSQL
    U->>S: 이력서 올리기
    S->>D: 자료 저장 후 커밋
    S-->>U: 바로 응답 (0.03초)
    S->>Q: 커밋된 뒤 분석 맡기기
    Q->>P: 분석 요청
    P->>P: 글 추출, 문단 나누기, 임베딩
    P->>D: 문단과 벡터 저장
    Q->>D: 완료 또는 실패 기록
    loop 3초마다
        U->>S: 분석 상태 확인
    end
```

- 분석은 동시에 2건씩 처리하고 50건까지 기다립니다. 대기열이 가득 차면 버리지 않고 요청한 쪽에서 직접 처리합니다.
- 한 건에 2초 걸리는 가짜 AI 서버로 이력서 60건을 한꺼번에 올렸을 때 빠짐없이 처리됐습니다.

### 배포

`deploy` 브랜치에 올리면 GitHub Actions가 코드를 S3에 올리고, SSM으로 AWS 서버에 배포 명령을 보냅니다. AWS 키를 저장소에 두지 않고 OIDC 임시 권한을 쓰며, 새 버전이 켜지지 않으면 이전 버전으로 되돌립니다. 자동 배포는 팀 저장소에서만 동작합니다.

<p align="right"><a href="#readme-top">맨 위로</a></p>

## 매칭률은 이렇게 계산합니다

**AI는 요건마다 충족 여부만 판정하고, 점수는 코드가 계산합니다.**

1. **좁히기** — 벡터 유사도로 내 자료와 가까운 공고 5건을 찾습니다.
2. **근거 찾기** — 요건마다 관련 있는 문단을 3개씩 찾습니다.
3. **판정하기** — Gemini가 문단을 읽고 요건별로 판정합니다. 근거로 든 문장이 원문에 없으면 누락으로 바꿉니다.
4. **계산하기** — 정해진 점수로 매칭률을 냅니다.

| 판정 | 점수 |
|---|---:|
| 충족 | 1점 |
| 보완 필요 | 0.5점 |
| 누락 | 0점 |

필수 요건은 다른 요건보다 2배로 계산합니다. "경력 3년 이상"처럼 숫자로 정해지는 요건은 AI 대신 코드가 비교합니다.

## 데이터베이스

전체 27개 테이블 중 핵심 12개입니다. 요건별 판정(`requirement_results`)이 공고 요건과 분석을 잇고, 판정 근거(`evidences`)가 자료의 문단까지 이어집니다.

<img src="docs/images/erd.png" width="100%" alt="PROOF 핵심 ERD" />

전체 스키마는 [`pgSchema.sql`](PROOF_back/src/main/resources/db/pgSchema.sql)에 있습니다.

<p align="right"><a href="#readme-top">맨 위로</a></p>

## 트러블슈팅

### 1. 자료나 공고를 올리면 화면이 멈추는 문제

- **문제** 요건이 18개인 공고를 게시하면 7.4초 동안 화면이 멈췄습니다.
- **원인** Spring이 Python의 AI 분석이 끝날 때까지 기다린 뒤에 응답했습니다.
- **해결** DB 저장이 확정된 뒤(`AFTER_COMMIT`) 별도 스레드에서 분석하게 바꿨습니다. 저장이 끝나기 전에 분석이 시작되어 자료를 찾지 못하는 일도 함께 막았습니다.
- **결과** 응답 시간이 **0.03초**로 줄었습니다. 분석은 뒤에서 이어지며 이력서는 0.7초, 공고 요건은 2.2~7.3초 뒤에 끝났습니다.

### 2. 공고 요건이 가끔 비어 있는 문제

- **문제** 공고는 게시됐는데 요건이 하나도 없어 추천, 매칭, 첨삭을 모두 할 수 없었습니다.
- **원인** 같은 분석을 12번 돌리자 2번 실패했고, 모두 Gemini의 503(사용량 많음)이었습니다. 재시도 없이 바로 포기하고 있었습니다.
- **해결** Gemini 호출을 한곳으로 모아 모델마다 3번까지 시도하고, 안 되면 다음 모델로 넘어가게 했습니다. 전체 시간은 Spring의 대기 시간(120초)보다 짧은 90초로 제한했습니다.
- **결과** 오류를 섞은 가짜 Gemini 서버에 100번씩 요청했을 때 성공이 **78번에서 100번**으로 늘었습니다.

### 3. 첨삭이 없는 내용을 지어내는 문제

- **문제** 이력서에 없는 "Git으로 협업하며"가 추천 문장에 들어가고, 추천 문장이 아예 없는 경우도 많았습니다.
- **원인** PDF의 줄바꿈을 문장의 끝으로 잘못 봤고, AI의 답을 검사하는 단계가 없었습니다.
- **해결** 끊긴 줄을 이은 뒤 문장을 나누고, 원문에 없는 숫자나 영어 기술 이름이 들어간 추천은 코드로 걸러 냈습니다.
- **결과** 24번 시험에서 추천 문장이 하나 이상 나온 경우가 **14번에서 23번**으로 늘었고, 원문에 없는 기술이 들어간 경우는 2번에서 0번이 됐습니다.

### 4. 코드를 합치자 기능이 사라진 문제

- **문제** 새 커밋을 합친 뒤 공고 목록의 페이지 나누기와 마감 공고 제외 기능이 사라졌습니다.
- **원인** 예전 코드가 담긴 파일이 최신 코드를 덮어썼습니다. 충돌이 나지 않아 알아채기 어려웠습니다.
- **해결** 새 기능은 남기고 사라진 부분만 되살린 뒤, 공고 목록 테스트를 추가했습니다. 이후 합칠 때마다 Spring과 Python 테스트, 프론트엔드 빌드를 함께 돌렸습니다.

<details>
<summary><b>팀원이 해결한 문제 펼쳐 보기</b></summary>
<br />

| 문제 | 해결 | 결과 |
|---|---|---|
| 인증 메일을 다 보낼 때까지 화면이 멈춤 | 메일 전용 스레드 풀로 분리 | 응답 3.01초 → 0.014초 |
| 지원한 공고가 있는데 챗봇이 "없어요"라고 답함 | 상태 이름 뒤에 붙은 말을 떼고 검색 | 질문 24개 중 15개 → 24개 성공 |
| 음성 답변의 기술 용어를 잘못 받아 적음 | 기술 용어 목록을 함께 전송 | "패치 조인" → "fetch join" |
| 자료를 올릴 때 메모리를 많이 씀 | 임베딩 모델 교체, 문단을 하나씩 처리 | 최대 1,844MB → 984MB |

</details>

<p align="right"><a href="#readme-top">맨 위로</a></p>

## 기술 결정

| 고민 | 고른 것 | 이유 |
|---|---|---|
| 서버 구성 | **Spring + FastAPI** | 권한과 저장은 Spring, AI와 문서 처리는 라이브러리가 풍부한 Python이 유리 |
| 벡터 저장 | **PostgreSQL + pgvector** (벡터 전용 DB 대신) | 두 DB의 내용을 맞출 필요가 없고, 공고 상태나 마감일 조건과 벡터 검색을 SQL 한 번에 처리 |
| 비동기 처리 | **Spring `@Async`** (Kafka, RabbitMQ 대신) | 서버 한 대와 지금 작업량에는 충분하고, 관리할 서버를 늘리지 않음 |
| 매칭 방식 | **벡터 검색 + LLM** | LLM으로 모든 공고를 판정하면 느리고 호출 한도를 빨리 씀. 벡터로 좁힌 뒤 판정만 맡김 |
| 임베딩 | **로컬 ONNX 모델** | 호출 한도와 상관없이 우리 서버에서 처리 |
| 로그인 | **Access Token 30분 + Refresh Token 14일** | 토큰이 새도 피해를 줄이면서, 자주 로그인하지 않게 함. Refresh Token은 한 번 쓰면 새로 발급 |
| 면접 진행 알림 | **SSE** (웹소켓 대신) | 서버에서 화면으로만 알리면 되므로 더 간단함 |

## 기술 스택

| 분야 | 사용 기술 |
|---|---|
| 프론트엔드 | React 19, React Router 7, Vite 8 |
| 백엔드 | Java 17, Spring Boot 4.2, Spring Security, Spring Data JPA, JWT, OAuth2 |
| AI 서버 | Python 3.12, FastAPI, Gemini API, ONNX Runtime, Snowflake arctic-embed-m v2.0, PyMuPDF |
| 데이터 | PostgreSQL, pgvector, Redis 7 |
| 이탈 예측 | LightGBM |
| 배포와 운영 | AWS (EC2, S3, SSM), GitHub Actions, Docker Compose, Prometheus, Grafana, Firebase FCM |
| 협업 | GitHub, Jira, Figma |

## 실행 방법

**준비물**: JDK 17, Python 3.12, Node.js, Docker Desktop, Gemini API 키

### 1. 데이터베이스와 Redis

```bash
docker run -d --name pgvector-db -e POSTGRES_USER=root -e POSTGRES_PASSWORD=<DB 비밀번호> -e POSTGRES_DB=proof -p 127.0.0.1:5432:5432 pgvector/pgvector:0.8.7-pg19-trixie

cd PROOF_back
docker compose up -d redis
```

서버 상태 화면까지 보려면 `docker compose up -d prometheus grafana`도 실행합니다.

### 2. Spring 서버 (8080)

`PROOF_back/src/main/resources/application-local.properties.example`을 같은 폴더에 `application-local.properties`로 복사하고 값을 채웁니다.

| 항목 | 값 |
|---|---|
| `spring.datasource.password` | 위에서 정한 DB 비밀번호 |
| `jwt.secret` | `openssl rand -base64 32`로 만든 값 |
| `spring.sql.init.mode` | 처음 켤 때만 `always`. 테이블과 시연용 데이터를 만듭니다 |

> [!WARNING]
> `always`로 켜면 기존 테이블을 지우고 새로 만듭니다. 처음 한 번 켠 뒤에는 `never`로 바꾸세요.

```bash
cd PROOF_back
./gradlew bootRun
```

### 3. AI 서버 (8000)

`PROOF_python/.env` 파일을 만듭니다.

```properties
DATABASE_URL=postgresql://root:<DB 비밀번호>@localhost:5432/proof
GEMINI_API_KEY=<Gemini API 키>
```

```bash
cd PROOF_python
python -m venv .venv
.venv\Scripts\activate            # macOS, Linux: source .venv/bin/activate
pip install -r requirements.txt
python AppStart.py
```

임베딩 모델(약 330MB)은 저장소에 없습니다. 켜기 전에 [AI 서버 README](PROOF_python/README.md#임베딩-모델-snowflake-arctic-embed-m-v20-onnx-int8)의 명령으로 받아 주세요.

모의 면접을 쓰려면 질문을 한 번 등록합니다. Spring 서버를 먼저 켜서 테이블을 만든 뒤 실행하세요.

```bash
python -m interview.import_questions "interview/data/interview.json"
```

### 4. 웹 화면 (5173)

```bash
cd PROOF_front
npm install
npm run dev
```

http://localhost:5173 에 접속합니다. 로그인 화면의 "시연용 계정"을 누르면 아이디와 비밀번호가 채워집니다.

### 테스트

```bash
cd PROOF_back && ./gradlew test
cd PROOF_python && python -m pytest
```

> [!CAUTION]
> `application-local.properties`와 `.env`에는 비밀번호와 키가 들어 있습니다. 두 파일은 `.gitignore`에 있으며 커밋하지 않습니다.

<p align="right"><a href="#readme-top">맨 위로</a></p>

## 폴더 구조

```
proof/
├─ PROOF_back/                Spring Boot 서버
│  ├─ src/main/java/com/proof/
│  │  ├─ user/  company/      회원, 로그인, 행동 로그, 기업 승인
│  │  ├─ document/            자료 등록, 버전 관리, 비동기 임베딩
│  │  ├─ experience/          경험 공간
│  │  ├─ posting/             공고, 요건 분석
│  │  ├─ analysis/  recommendation/   요건 매칭, 공고 추천
│  │  ├─ coverletter/  interview/  chatbot/   첨삭, 모의 면접, 챗봇
│  │  ├─ application/  report/  notification/   지원, 신고, 푸시 알림
│  │  └─ global/              공통 응답, 보안, 파일 암호화, Redis
│  ├─ monitoring/             Prometheus, Grafana 설정
│  └─ docker-compose.yml      Redis, Prometheus, Grafana
├─ PROOF_python/              FastAPI 서버
│  ├─ core/                   Gemini 호출, 파일 복호화, 지표
│  ├─ embedding/  ocr/        글 추출, 문단 나누기, 임베딩, 파일 읽기
│  ├─ rag/                    근거 검색, 요건 판정, 매칭률
│  ├─ feedback/  interview/  chatbot/  experience/
│  └─ tests/  eval/           테스트, 품질 평가
├─ PROOF_front/               React 웹
└─ docs/images/               README 이미지
```

## 한계와 다음 계획

| 지금의 한계 | 다음 계획 |
|---|---|
| 서버가 강제로 꺼지면 기다리던 분석이 사라짐 | 다시 켜질 때 끝나지 않은 분석을 찾아 이어서 실행 |
| 이름과 연락처를 가리지 않고 Gemini에 보냄 | 보내기 전에 개인정보 가리기 |
| 분석 중이라는 것만 알려 주고 진행 단계는 보여 주지 않음 | 글 추출, 문단 나누기, 저장 단계로 나눠 표시 |
| 공고 검색에서 띄어쓰기가 다르면 찾지 못함 | 띄어쓰기를 무시하고 비교, 비슷한 글자 검색 |
| 자동 배포 전에 테스트를 돌리지 않음 | 테스트를 통과해야 배포되게 변경 |
| GitHub는 README만 읽음 | 실제 코드를 읽어 내 코드로 묻는 모의 면접 |
| 이탈 예측 모델을 더미 데이터로 학습함 | 실제 행동 기록이 쌓이면 다시 학습 |

<p align="right"><a href="#readme-top">맨 위로</a></p>
