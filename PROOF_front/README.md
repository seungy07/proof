# PROOF 프론트엔드

> 채용공고의 요건과 내 자료를 비교해 근거와 매칭률을 보여 주는 취업 준비 플랫폼, PROOF의 **React 웹 화면**입니다.

개인 회원, 기업 회원, 관리자 화면이 들어 있습니다. 모든 요청은 [Spring 서버](../PROOF_back/README.md)로 보내고, AI 서버는 직접 부르지 않습니다.
서비스 전체 소개와 화면은 [프로젝트 README](../README.md)에 있습니다.

**개발 기간** 2026.11.26 ~ 2026.12.28

## 기술 스택

React 19, React Router 7, Vite 8, Oxlint

## 실행 방법

**준비물**: Node.js, 켜져 있는 Spring 서버(8080)

```bash
npm install
npm run dev
```

http://localhost:5173 에 접속합니다. 로그인 화면의 "시연용 계정"을 누르면 아이디와 비밀번호가 채워집니다. 시연용 데이터를 넣은 DB에서만 로그인됩니다.

| 명령어 | 하는 일 |
|---|---|
| `npm run dev` | 개발 서버 실행. `/api` 요청은 `localhost:8080`으로 전달 |
| `npm run build` | 배포용 파일 만들기 |
| `npm run preview` | 만든 파일 미리 보기 |
| `npm run lint` | 코드 검사 |

관리자의 "서버 상태" 화면은 Grafana를 보여 줍니다. 주소가 `http://localhost:3000`이 아니면 환경 변수 `VITE_GRAFANA_URL`로 바꿉니다.

## 화면과 주소

| 구분 | 주소 | 화면 |
|---|---|---|
| 공통 | `/`, `/login`, `/signup`, `/c/signup` | 첫 화면, 로그인, 개인 가입, 기업 가입 |
| 공통 | `/terms`, `/privacy` | 이용약관, 개인정보처리방침 |
| 개인 | `/p` | 홈 |
| 개인 | `/p/documents` | 내 자료 |
| 개인 | `/p/space`, `/p/space/:nodeId` | 경험 공간 |
| 개인 | `/p/recommend`, `/p/recommend/result` | 공고 추천 |
| 개인 | `/p/postings`, `/p/postings/:postingId` | 공고 목록, 공고 상세와 요건 비교 |
| 개인 | `/p/bookmarks` | 관심 공고 |
| 개인 | `/p/cover-letter` | 자소서 첨삭 |
| 개인 | `/p/applications` | 지원 내역 |
| 개인 | `/p/interviews`, `/p/interviews/:interviewId` | AI 모의 면접 |
| 개인 | `/p/app` | 안드로이드 앱 내려받기 |
| 기업 | `/c` | 홈 |
| 기업 | `/c/postings/new` | 공고 등록 |
| 기업 | `/c/applicants`, `/c/applications/:applicationId` | 지원자 목록, 지원서 검토 |
| 관리자 | `/a` | 대시보드 |
| 관리자 | `/a/companies`, `/a/reports` | 기업 승인, 신고 처리 |
| 관리자 | `/a/churn`, `/a/push` | 이탈 위험 회원, 푸시 발송 |
| 관리자 | `/a/monitoring` | 서버 상태 |

`/p`, `/c`, `/a` 화면은 역할이 맞는 회원만 들어갈 수 있습니다. 분석 이력(`/p/analyses/:analysisId`)과 수정 전후 비교(`/p/compare`)는 준비 중 화면입니다.

## 폴더 구조

```
src/
├─ App.jsx                화면 주소와 역할 확인
├─ api/
│  ├─ http.js             공통 요청, 로그인 토큰 갱신
│  ├─ api.js              회원, 자료, 지원, 관리자 API
│  ├─ postingApi.js       공고, 관심 공고
│  ├─ analysisApi.js      요건 비교
│  ├─ interviewApi.js     모의 면접
│  ├─ experienceApi.js    경험 공간
│  ├─ chatApi.js          챗봇
│  └─ data.js             초기 화면용 예시 데이터 (일부 함수에 남아 있음)
├─ components/            레이아웃, 요건별 근거, 신고, 챗봇
└─ pages/
   ├─ landing/            로그인 전 첫 화면
   ├─ personal/           개인 회원
   ├─ company/            기업 회원
   ├─ admin/              관리자
   └─ Auth.jsx            로그인, 가입
```

## 배포

팀 저장소에서는 GitHub Actions가 빌드해 AWS에 배포했습니다. 이 저장소에서는 워크플로가 하위 폴더에 있어 실행되지 않습니다.
