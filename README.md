<p align="center">
  <img src="docs/images/logo.svg" alt="Book-Eum 로고" width="264">
</p>

# Book-Eum · AI Text Analysis

EPUB 도서의 챕터를 추출하고, OpenAI로 분위기와 음악적 특징을 분석하는 FastAPI 서버입니다. 챕터별 분석 결과를 Java 백엔드에 전달해 독서용 배경 음악 생성에 활용합니다.

[시작하기](#시작하기) · [API](#api) · [백엔드 연동](#백엔드-연동) · [프로젝트 구조](#프로젝트-구조) · [문제 해결](#문제-해결)

## 주요 기능

- **EPUB 파싱**: HTML 제목에서 챕터를 찾고 본문을 UTF-8 텍스트 파일로 저장합니다.
- **음악 특성 분석**: 한국어·영어 본문에서 분위기, 감정, 장르, 악기, 템포, 키워드를 추출합니다. 결과 값은 영어입니다.
- **챕터별 콜백**: 분석한 챕터를 Java 서버로 순차 전송합니다.
- **로컬 확인**: 상태 확인 API, Swagger UI, 콜백 수신용 모의 서버를 제공합니다.

```text
Java 백엔드 → POST /books/analyze → EPUB 추출 → OpenAI 분석
     ↑                                          │
     └──── POST /books/analyze/callback ─────────┘
     └──── 음악 생성 서버 호출 (별도 서비스)
```

이 서버는 분석을 담당합니다. MusicGen 프롬프트 구성과 WAV 생성은 워크스페이스의 별도 `ai-music` 서비스가 담당합니다.

## 시작하기

### 1. 환경 준비

Python 3, OpenAI API 키, 서버에서 읽을 수 있는 EPUB 파일이 필요합니다. 실제 콜백 연동에는 Java 백엔드 또는 아래 모의 서버도 실행해야 합니다. 현재 의존성 목록과 버전 잠금 파일은 없으며, 다음은 소스의 import 기준 설치 명령입니다.

`ai-text-analysis` 디렉터리에서 실행합니다.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi uvicorn 'pydantic>=2' openai python-dotenv requests EbookLib beautifulsoup4
```

`.env` 파일을 만들고 키를 설정합니다. `.env`는 기존 `.gitignore`에 포함되어 있습니다.

```dotenv
OPENAI_API_KEY=your_openai_api_key
```

### 2. 실행 전 설정

> [!IMPORTANT]
> 현재 `utils.py`는 `config.py`에 없는 `MUSIC_DIR`를 import하므로, 그대로 실행하면 `ImportError`가 발생합니다. 실행하려면 먼저 아래 설정을 `config.py`의 `OUTPUT_DIR` 정의 뒤에 추가해야 합니다.

```python
MUSIC_DIR = os.path.join(OUTPUT_DIR, "music")
os.makedirs(MUSIC_DIR, exist_ok=True)
```

분석 흐름에서는 음악 파일을 저장하지 않지만, 기존 `save_music_locally()` 유틸리티가 이 경로를 참조합니다. 해당 유틸리티까지 사용한다면 `scipy`도 별도로 설치해야 합니다.

| 설정 | 위치 | 기본값·동작 |
| --- | --- | --- |
| OpenAI API 키 | `.env`의 `OPENAI_API_KEY` | `config.py`에서 로드 |
| 분석 모델 | `analyze.py`의 `model` | `gpt-4o-mini` |
| 분석 서버 주소 | `app.py`의 실행부 | `0.0.0.0:8000` |
| Java 콜백 URL | `app.py`의 `JAVA_ANALYSIS_CALLBACK_URL` | `http://localhost:8080/books/analyze/callback` |
| 추출 텍스트 경로 | `config.py`의 `TEXT_DIR` | 실행 디렉터리 기준 `output/texts/` |

콜백 URL과 모델은 현재 코드에 고정되어 있습니다. 환경변수로 변경하는 기능은 없습니다.

### 3. 서버 실행

```bash
python app.py
```

- Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)
- 상태 확인: [http://localhost:8000/health](http://localhost:8000/health)

```bash
curl http://localhost:8000/health
```

```json
{"status":"healthy","mode":"async-pipeline"}
```

상태 확인은 OpenAI나 Java 서버 연결을 검사하지 않습니다.

## API

### 도서 분석 — `POST /books/analyze`

```bash
curl -X POST http://localhost:8000/books/analyze \
  -H 'Content-Type: application/json' \
  -d '{"isbn":"9780000000000","file_url":"/absolute/path/to/book.epub"}'
```

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `isbn` | string | 콜백과 최종 응답에 포함할 도서 식별자 |
| `file_url` | string | **분석 서버의 로컬 EPUB 파일 경로**. HTTP URL 다운로드는 지원하지 않음 |

요청은 모든 챕터의 처리 루프가 끝날 때까지 응답을 기다립니다. 작업 ID를 즉시 반환하는 백그라운드 작업 API는 아닙니다.

응답 예시:

```json
{
  "status": "success",
  "message": "Analysis completed.",
  "isbn": "9780000000000",
  "total_chapters": 3
}
```

> [!NOTE]
> `total_chapters`는 추출된 챕터 수입니다. 챕터 분석 중 예외가 발생하면 다음 챕터로 넘어가며, 콜백 실패도 로그만 남깁니다. 따라서 `success`와 챕터 수만으로 모든 분석·저장 성공을 판단할 수 없습니다.

### 챕터 분석 콜백

각 챕터 처리 후 `JAVA_ANALYSIS_CALLBACK_URL`로 아래 형태의 JSON을 POST합니다. 값은 예시이며 실행마다 달라질 수 있습니다.

```json
{
  "isbn": "9780000000000",
  "chapter_number": 1,
  "main_mood": "melancholic",
  "emotions": ["sadness", "nostalgia"],
  "genres": ["ambient", "classical", "cinematic"],
  "instruments": ["piano", "cello", "strings"],
  "tempo": ["slow"],
  "keywords": ["reflective", "gentle", "atmospheric"]
}
```

콜백 타임아웃은 5초이며 HTTP `200`을 성공으로 처리합니다. 재전송이나 분석 JSON의 로컬 저장 기능은 없습니다.

## 백엔드 연동

### Java 백엔드

Java의 `BookAnalysisService`가 `isbn`과 로컬 EPUB 경로를 보내고, `ChapterController`의 `POST /books/analyze/callback`이 챕터 결과를 받습니다. 저장 후 음악 생성 요청은 Java에서 보냅니다.

- Java의 `ai.base-url`과 `ai.analysis.request`를 분석 서버 주소·경로에 맞춥니다.
- Java와 Python이 별도 호스트·컨테이너에서 실행된다면 EPUB을 같은 경로로 읽을 수 있는 공유 저장소 등이 필요합니다. 콜백 주소의 `localhost`도 Java에 도달할 수 있는 주소로 변경해야 합니다.
- Java에는 결과 배열을 기대하는 구형 `BookAnalysisClient`도 있습니다. 현재 Python의 최종 응답은 메타데이터 객체이므로 그대로는 호환되지 않습니다.

### 모의 서버로 확인

`mock_java_server.py`의 수신 경로는 현재 `/api/python/analysis/callback`입니다. 모의 서버를 사용하려면 `app.py`의 상수를 아래 URL로 변경하고 분석 서버를 재시작합니다.

```python
JAVA_ANALYSIS_CALLBACK_URL = "http://localhost:8080/api/python/analysis/callback"
```

별도 터미널에서 가상환경을 활성화하고 실행합니다. Java 백엔드와 동일한 8080 포트를 사용하므로 둘 중 하나만 실행합니다.

```bash
python mock_java_server.py
```

분석 요청을 보내면 모의 서버 터미널에 챕터별 JSON이 표시됩니다. 모의 서버는 수신 확인용이며 DB 저장이나 음악 생성을 수행하지 않습니다.

## 프로젝트 구조

```text
.
├── app.py                 # 분석 API·데이터 모델·Java 콜백
├── analyze.py             # OpenAI 기반 음악 특성 분석
├── utils.py               # EPUB 추출·텍스트 저장·구형 음악 저장 유틸리티
├── config.py              # API 키·출력 디렉터리
├── mock_java_server.py    # 로컬 확인용 콜백 수신 서버
├── docs/images/logo.svg   # 워크스페이스의 기존 Book-Eum 로고
└── output/texts/          # 실행 시 생성: <EPUB 파일명>/chapter_01.txt 등
```

EPUB은 `h1`~`h4`의 `Chapter`, `제1장`, `1장`, `PART 1` 등의 패턴으로 챕터 후보를 고릅니다. 일치하는 항목이 없으면 모든 HTML 문서를 후보로 사용합니다. 각 후보의 `<p>` 요소를 합치고, 앞뒤 공백 제거 후 100자 미만인 본문은 건너뜁니다. 이 과정에서 챕터 번호가 연속되지 않을 수 있습니다.

## 문제 해결

| 증상 | 확인 사항 |
| --- | --- |
| `cannot import name 'MUSIC_DIR'` | 「실행 전 설정」에 따라 `config.py`에 정의 추가 |
| API 키 관련 오류 | `.env` 위치와 `OPENAI_API_KEY` 확인 |
| EPUB을 찾지 못함 | Python에서 읽을 수 있는 로컬 경로인지 확인. URL과 `file://` 형식은 지원하지 않음 |
| 챕터가 추출되지 않음 | `<p>` 본문 유무, 100자 조건, 제목 패턴 확인 |
| 콜백 `404` | Java와 모의 서버의 수신 경로가 다르므로 URL 대조 |
| 콜백 실패·시간 초과 | 8080 포트 수신 서버, 연결 주소, 5초 이내 응답 여부 확인 |
| `success`인데 결과 부족 | 분석 서버의 챕터별 오류 로그와 수신 측 확인 |
| 요청 검증 오류 `422` | `isbn`과 `file_url`을 문자열로 지정 |

파일 미발견·챕터 없음 오류도 현재는 바깥쪽 예외 처리에 의해 HTTP `500`으로 반환됩니다. 본문 분할·길이 제한 처리가 없어 긴 챕터는 모델 입력 한도 등으로 실패할 수 있습니다. 또한 동기 OpenAI·HTTP 호출을 async 엔드포인트 안에서 실행하므로 동시 처리에 제약이 있습니다.

자동 테스트는 포함되어 있지 않습니다. 동작은 `/health`, Swagger UI, 짧은 EPUB과 모의 서버 수신 로그로 확인할 수 있습니다. 실제 분석에서는 챕터 본문이 OpenAI로 전송되며 API 이용이 발생합니다.
