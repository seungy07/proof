# PROOF AI 서버

> 채용공고의 요건과 내 자료를 비교해 근거와 매칭률을 보여 주는 취업 준비 플랫폼, PROOF의 **FastAPI 서버**입니다.

글 추출, 임베딩, 요건 매칭, 자소서 첨삭, 모의 면접, 챗봇을 맡습니다. [Spring 서버](../PROOF_back/README.md)만 이 서버를 부르며, `X-Internal-Key` 헤더로 확인합니다.
서비스 전체 소개와 화면은 [프로젝트 README](../README.md)에 있습니다.

**개발 기간** 2026.11.26 ~ 2026.12.28

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어와 프레임워크 | Python 3.12, FastAPI |
| LLM | Gemini API (`gemini-3.5-flash-lite`, 막히면 `gemini-3.5-flash`, `gemini-3.1-flash-lite` 순서로 전환) |
| 임베딩 | Snowflake arctic-embed-m v2.0 (ONNX int8, 내 컴퓨터 CPU에서 실행) |
| DB | PostgreSQL + pgvector (벡터 전용 DB 없음) |
| 문서 처리 | PyMuPDF, langchain-text-splitters |
| 운영과 테스트 | Prometheus 지표, pytest |

## API

| 주소 | 하는 일 |
|---|---|
| `POST /embedding/documents` | 자료의 글을 뽑아 문단으로 나누고 벡터로 저장 |
| `POST /embedding/postings` | 공고에서 요건을 뽑고 벡터로 저장 |
| `POST /rag/recommendations` | 내 자료와 가까운 공고 추천 |
| `POST /rag/posting-match` | 공고 하나와 내 자료를 요건별로 비교 |
| `POST /feedback` | 자소서 첨삭 |
| `POST /experience/extract` | 자료를 경험별로 정리 |
| `POST /ocr/posting` | 공고 파일에서 입력 칸에 들어갈 내용 읽기 |
| `POST /ocr/business-registration` | 사업자등록증 읽기 |
| `POST /interview/questions`, `/grade`, `/feedback` | 모의 면접 질문 고르기, 답변 채점, 종합 평가 |
| `POST /interview/speech`, `/transcription` | 질문 읽어 주기, 음성 답변 받아쓰기 |
| `POST /chat` | 챗봇이 할 일과 검색어 고르기 |
| `GET /health`, `/metrics` | 서버 상태, Prometheus 지표 |

Gemini는 모두 `core/gemini.py`를 거쳐 부릅니다. 모델마다 3번까지 시도하고, 동시에 3건까지만 보내며, 전체 시간은 90초로 제한합니다.

## 실행 방법

**준비물**: Python 3.12, 켜져 있는 PostgreSQL, Gemini API 키

테이블은 Spring 서버가 만듭니다. DB가 비어 있다면 [백엔드 실행 방법](../PROOF_back/README.md#실행-방법)을 먼저 따라 해 주세요.

### 1. 패키지 설치

```bash
python -m venv .venv
.venv\Scripts\activate            # macOS, Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### 2. 임베딩 모델 받기

[아래 설명](#임베딩-모델-snowflake-arctic-embed-m-v20-onnx-int8)의 명령으로 한 번만 받습니다 (약 330MB).

### 3. `.env` 만들기

이 폴더에 `.env` 파일을 만듭니다. 이 파일은 커밋되지 않습니다.

```properties
DATABASE_URL=postgresql://root:<DB 비밀번호>@localhost:5432/proof
GEMINI_API_KEY=<Gemini API 키>
```

| 선택 항목 | 용도 |
|---|---|
| `GEMINI_API_KEY_2` | 두 번째 Gemini 키 |
| `GEMINI_MODEL`, `GEMINI_FALLBACK_MODELS` | 기본 모델과 전환할 모델 (쉼표로 구분) |
| `INTERNAL_API_KEY` | Spring과 같은 값. 비워 두면 확인하지 않음 (로컬용) |
| `FILE_ENCRYPTION_KEYS`, `FILE_ENCRYPTION_ACTIVE_KEY` | Spring이 파일을 암호화할 때 쓰는 키와 같은 값 |

### 4. 서버 켜기

```bash
python AppStart.py
```

http://127.0.0.1:8000/docs 에서 API 문서를 볼 수 있습니다.

### 5. 모의 면접 질문 등록 (처음 한 번)

```bash
python -m interview.import_questions "interview/data/interview.json"
```

질문 5,250개를 DB에 넣습니다. DB를 새로 만들면 다시 등록해야 합니다.

### 6. 테스트

```bash
python -m pytest
```

커밋 전에 비밀값이 섞였는지 검사하려면 `proof` 폴더에서 `pre-commit install -c PROOF_python/.pre-commit-config.yaml`을 한 번 실행합니다.

## 임베딩 모델 (Snowflake arctic-embed-m v2.0, ONNX int8)

문서 청크와 공고 요건을 벡터로 바꾸는 모델입니다. 768차원 출력의 앞 256개만 다시 정규화해 씁니다(MRL). DB 벡터 컬럼도 `vector(256)`입니다. API 키 없이 로컬 CPU에서 onnxruntime으로 실행됩니다.
[Snowflake/snowflake-arctic-embed-m-v2.0](https://huggingface.co/Snowflake/snowflake-arctic-embed-m-v2.0) 저장소가 함께 제공하는 int8 양자화 파일을 씁니다.
라이선스는 Apache 2.0입니다.

> 이전 모델(EmbeddingGemma)로 만든 벡터와 섞어 쓸 수 없습니다. 모델을 바꾼 뒤에는 DB에 저장된 청크·요건·공고 벡터를 모두 다시 만들어야 합니다.

### 설치 (PC마다 최초 1회)

`pip install -r requirements.txt`까지 마친 뒤, 가상환경을 켠 상태에서 프로젝트 폴더(`AppStart.py`가 있는 폴더)에서 실행합니다 (약 330MB).
받은 뒤 `models/snowflake-arctic-embed-m-v2.0-onnx/onnx/` 안에 `model_quantized.onnx`(약 311MB)가 있어야 합니다.
버전이 바뀌면 저장된 벡터와 어긋나므로 `--revision`으로 고정한 파일을 받습니다.

```powershell
hf download Snowflake/snowflake-arctic-embed-m-v2.0 onnx/model_quantized.onnx tokenizer.json tokenizer_config.json special_tokens_map.json config.json --revision 95c2741480856aa9666782eb4afe11959938017f --local-dir models/snowflake-arctic-embed-m-v2.0-onnx
```

받은 파일의 SHA256이 아래와 같은지 확인합니다 (`Get-FileHash 파일경로`, Hugging Face 저장소의 값과 같습니다).

- `onnx/model_quantized.onnx`: `03d923bb1850ebdccb068e2f3abd8aa43fe81c50d07d037ef103fe3d0fb78e3b`
- `tokenizer.json`: `f1cc44ad7faaeec47241864835473fd5403f2da94673f3f764a77ebcb0a803ec`

모델은 `models/snowflake-arctic-embed-m-v2.0-onnx`에 저장됩니다. 이 폴더는 `.gitignore`에 들어 있어 커밋되지 않습니다.
서버를 켜면 이 폴더에서 자동으로 불러오고, 폴더가 없으면 위 명령을 실행하라는 오류가 납니다.

받기가 거부되면 [토큰 설정](https://huggingface.co/settings/tokens)에서 Read 권한 토큰을 만들고 `hf auth login`으로 로그인한 뒤 다시 받습니다. 토큰은 코드나 README에 적지 않습니다.

## 폴더 구조

```
PROOF_python/
├─ AppStart.py        서버 시작, 내부 키 확인
├─ core/              Gemini 호출, 파일 복호화, 지표
├─ embedding/         글 추출, 문단 나누기, 임베딩
├─ rag/               근거 검색, 요건 판정, 매칭률
├─ feedback/          자소서 첨삭
├─ experience/        경험 정리
├─ ocr/               공고 파일과 사업자등록증 읽기
├─ interview/         모의 면접, 음성, 질문 등록
├─ chatbot/           챗봇
├─ db/                DB 스키마 (참고용, 실제로는 Spring 쪽 파일을 사용)
├─ eval/              품질 평가
└─ tests/             테스트
```
