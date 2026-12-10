# FastAPI를 활용한 인공지능 모델 서빙 — 개념 정리

## 목차

1. [FastAPI와 웹 API](#api)
2. [HTTP 요청과 응답](#http)
3. [Pydantic과 데이터 검증](#pydantic)
4. [프로젝트 구조와 환경 설정](#structure)
5. [SQLAlchemy ORM과 데이터베이스](#orm)
6. [의존성 주입과 트랜잭션](#di)
7. [동기·비동기 프로그래밍](#async)
8. [Lifespan, app.state와 BackgroundTasks](#lifecycle)
9. [인증과 인가](#auth)
10. [파일 업로드와 데이터 관리](#files)
11. [AI 모델 서빙](#serving)
12. [LLM과 스트리밍 응답](#llm)
13. [프론트엔드와 API 연동](#frontend)
14. [Git과 GitHub Flow](#git)

<a id="api"></a>
## 1. FastAPI와 웹 API

### API란?

API(Application Programming Interface)는 서로 다른 소프트웨어가 정해진 방식으로 기능을 호출하고 데이터를 주고받기 위한 인터페이스이다. 웹 API에서는 클라이언트가 HTTP 요청을 보내고 서버가 데이터를 처리하여 HTTP 응답을 반환한다.

```text
클라이언트 → HTTP 요청 → 서버 → 데이터 처리 → HTTP 응답 → 클라이언트
```

### FastAPI

FastAPI는 Python의 타입 힌트를 활용하여 웹 API를 만드는 프레임워크이다. 요청 데이터 자동 검증, OpenAPI 명세 생성, Swagger UI, 비동기 처리를 지원하므로 백엔드 API와 AI 모델 서빙에 활용할 수 있다.

| 프레임워크 | 특징 |
| --- | --- |
| Django | ORM, 관리자 페이지 등 웹 서비스에 필요한 기능을 폭넓게 제공 |
| Flask | 가벼운 핵심 기능과 확장 가능한 구조 |
| FastAPI | 타입 기반 검증, 자동 API 문서, 비동기 처리 지원 |

- **Uvicorn**: HTTP 요청을 받아 ASGI 애플리케이션에 전달하는 서버.
- **ASGI**: 비동기 웹 서버와 Python 애플리케이션 사이의 인터페이스 규격.
- **Starlette**: FastAPI의 라우팅 및 웹 처리 기반.
- **OpenAPI**: API 경로, 요청 및 응답의 구조를 표현하는 명세.
- **Swagger UI**: OpenAPI 명세를 바탕으로 API를 확인하고 요청을 보내는 웹 인터페이스(`/docs`).

### 기본 구조와 데코레이터

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello FastAPI"}
```

데코레이터는 함수를 감싸거나 함수에 기능을 등록하는 Python 문법이다. FastAPI에서 `@app.get("/")`는 해당 함수를 GET 요청의 엔드포인트로 등록한다. 요청이 들어오면 라우팅과 입력 검증을 거쳐 함수가 실행된다.

```bash
uvicorn main:app --reload
```

`main:app`은 `main.py` 모듈에 있는 `app` 객체를 의미한다. `--reload`는 개발 중 코드 변경 시 서버를 다시 시작하는 옵션이다.

<a id="http"></a>
## 2. HTTP 요청과 응답

### 요청 데이터 전달 방식

| 구분 | 역할 | 예시 |
| --- | --- | --- |
| Path Parameter | 특정 리소스 식별 | `/users/3` |
| Query Parameter | 검색·필터·정렬 조건 | `/posts/search?q=python` |
| Request Body | 생성·수정 등에 필요한 데이터 | JSON 본문 |
| Header | 요청 관련 부가 정보 | `Authorization: Bearer <token>` |
| Cookie | 브라우저가 보관하고 요청에 전달하는 데이터 | refresh token |

```python
from fastapi import Path, Query

@app.get("/users/{user_id}/posts")
def get_posts(
    user_id: int = Path(ge=1),
    limit: int = Query(10, ge=1, le=100),
):
    return {"user_id": user_id, "limit": limit}
```

`/users/3/posts?limit=5`에서 `3`은 Path Parameter, `5`는 Query Parameter이다. `Path`, `Query`를 사용하면 타입뿐 아니라 값의 범위와 문자열 길이도 검증할 수 있다. `/posts/search`처럼 고정된 경로는 `/posts/{post_id}`처럼 겹칠 수 있는 동적 경로보다 먼저 등록한다.

### REST API와 CRUD

REST 방식에서는 리소스를 URL로 표현하고 HTTP 메서드를 통해 수행할 동작을 구분한다.

| CRUD | HTTP 메서드 | 의미 | 게시판 예시 |
| --- | --- | --- | --- |
| Read | GET | 조회 | `/posts`, `/posts/{post_id}` |
| Create | POST | 생성 | `/posts` |
| Update | PUT | 전체 표현 교체 | `/posts/{post_id}` |
| Update | PATCH | 부분 변경 | `/posts/{post_id}` |
| Delete | DELETE | 삭제 | `/posts/{post_id}` |

### HTTP 상태 코드

| 코드 | 의미 | 사용 예시 |
| --- | --- | --- |
| 200 OK | 정상 처리 | 목록 조회, 수정 |
| 201 Created | 리소스 생성 | 게시글 등록, 회원가입 |
| 204 No Content | 정상 처리, 응답 본문 없음 | 삭제 |
| 400 Bad Request | 요청이 업무 규칙에 맞지 않음 | 최소 나이가 최대 나이보다 큼 |
| 401 Unauthorized | 인증 실패 또는 인증 정보 없음 | 만료된 토큰 |
| 403 Forbidden | 접근 권한 부족 | 승인 대기자의 환자 조회 |
| 404 Not Found | 대상 리소스 없음 | 존재하지 않는 게시글 ID |
| 409 Conflict | 현재 상태와 충돌 | 중복 회원가입 |
| 422 Unprocessable Content | 요청 데이터 검증 실패 | 타입·필수 필드·범위 오류 |
| 500 Internal Server Error | 서버 내부 오류 | 처리되지 않은 예외 |

```python
if post is None:
    raise HTTPException(status_code=404, detail="존재하지 않는 게시물입니다.")
```

FastAPI에서는 입력 검증 실패에 대해 일반적으로 422를 반환한다. 형식은 올바르지만 실제 데이터가 없다면 애플리케이션에서 404를 반환할 수 있다. 목록 조회에서 결과가 없는 경우에는 정상적으로 `200`과 빈 배열 `[]`을 반환할 수 있다.

<a id="pydantic"></a>
## 3. Pydantic과 데이터 검증

Pydantic은 타입 힌트를 기반으로 데이터 구조를 정의하고 검증하는 라이브러리이다. FastAPI의 요청 모델과 응답 모델에 사용된다.

```python
from datetime import datetime
from pydantic import BaseModel, Field, ConfigDict

class CreatePostRequest(BaseModel):
    title: str = Field(min_length=1, max_length=100)
    content: str = Field(min_length=1)

class PostResponse(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    content: str
    created_at: datetime
```

위 코드는 게시판 실습을 바탕으로 길이 검증과 ORM 변환 설정을 추가한 개념 예제이다.

| 개념 | 역할 |
| --- | --- |
| `BaseModel` | 데이터 모델 정의 |
| `Field()` | 길이, 범위, 패턴 등의 제약과 문서용 예시 설정 |
| `field_validator` | 이메일이나 비밀번호 등 사용자 정의 검증 |
| `response_model` | 응답 데이터 검증, 직렬화 및 공개 필드 제한 |
| `model_validate()` | 입력 객체를 Pydantic 모델로 검증 |
| `model_dump()` | 모델을 Python 데이터로 변환 |
| `from_attributes=True` | ORM 객체의 속성으로부터 모델 구성 |

`str | None`은 null을 허용한다는 의미이다. `str | None = None`처럼 기본값도 지정해야 해당 필드를 생략할 수 있다.

```python
class UpdatePostRequest(BaseModel):
    title: str | None = None
    content: str | None = None

# PATCH 요청에서 실제 전달된 필드 중 None이 아닌 값만 추출
update_data = body.model_dump(exclude_unset=True, exclude_none=True)
```

`exclude_unset=True`는 입력하지 않은 필드를 제외하고, `exclude_none=True`는 값이 None인 필드를 제외한다. 명시적 null을 저장해야 하는 API라면 두 번째 옵션을 무조건 적용해서는 안 된다.

**ORM 모델과 Pydantic 모델의 차이:** ORM 모델은 DB에 저장할 구조를 정의하고 Pydantic 모델은 API에서 주고받을 데이터의 계약을 정의한다. 예를 들어 DB에 비밀번호 해시를 저장하더라도 응답 스키마에는 포함하지 않는다. SQLite에서 `String(100)`이라는 ORM 컬럼 선언만으로 문자열 길이 검증이 보장되는 것은 아니므로 요청 스키마에서도 필요한 검증을 적용한다.

<a id="structure"></a>
## 4. 프로젝트 구조와 환경 설정

### 계층별 역할

```text
app/
├── main.py          # 앱 생성 및 라우터 등록
├── apis/            # 요청 수신 및 응답 반환
├── schemas/         # 요청·응답 데이터 모델
├── services/        # 업무 규칙과 처리 흐름
├── repositories/    # 데이터베이스 조회·저장
├── models/          # ORM 테이블 정의
└── core/            # 설정, DB 연결, 인증 등 공통 기능
```

```mermaid
flowchart LR
    A[Client] --> B[API / Router]
    B --> C[Service]
    C --> D[Repository]
    D --> E[Database]
```

| 계층 | 환자 조회 API의 예 |
| --- | --- |
| API | 검색 파라미터를 받고 서비스를 호출 |
| Service | 나이 범위가 유효한지 등 업무 규칙 확인 |
| Repository | 검색 조건에 맞는 SQL 실행 |
| Model | 환자 테이블과 컬럼 정의 |
| Schema | 외부에 반환할 환자 정보 정의 |

작은 예제에서는 라우터에서 직접 조회·저장을 처리해도 되지만, 기능이 많아지면 역할을 분리하여 수정과 테스트의 범위를 줄일 수 있다.

### APIRouter

관련된 엔드포인트를 하나의 라우터로 묶고 `include_router()`로 앱에 등록한다. `prefix`는 공통 URL 경로, `tags`는 문서에서 API를 분류하는 데 사용한다.

```python
from fastapi import APIRouter

router = APIRouter(prefix="/api/v1/patients", tags=["patients"])

@router.get("")
def list_patients():
    return []

app.include_router(router)
```

### 환경 설정과 의존성 관리

`.env`에는 DB 연결 주소, JWT 비밀 키, API 키처럼 환경에 따라 달라지는 값을 저장한다. `pydantic-settings`의 `BaseSettings`로 설정값을 읽고 검증할 수 있다.

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    database_url: str
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

settings = Settings()
```

| 파일 | 역할 |
| --- | --- |
| `.env` | 실제 환경 설정값. Git에 포함하지 않음 |
| `.env.example` | 필요한 환경변수의 예시 |
| `.gitignore` | 버전 관리에서 제외할 파일 지정 |
| `pyproject.toml` | 프로젝트 설정과 패키지 의존성 선언 |
| `uv.lock` | 해결된 패키지 버전 고정 |

`uv sync`는 프로젝트 의존성을 동기화하고, `uv run`은 프로젝트 환경에서 명령을 실행한다.

<a id="orm"></a>
## 5. SQLAlchemy ORM과 데이터베이스

### ORM(Object-Relational Mapping)

ORM은 Python 클래스 및 객체와 관계형 데이터베이스의 테이블 및 행을 연결하는 방식이다. SQLAlchemy는 ORM 객체를 통해 SQL을 생성하고 실행한다.

```python
from datetime import datetime
from sqlalchemy import Integer, String, Text, DateTime, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    title: Mapped[str] = mapped_column(String(100))
    content: Mapped[str] = mapped_column(Text)
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
```

| 개념 | 역할 |
| --- | --- |
| Engine | DB 연결 및 연결 풀 관리 |
| Session | ORM 객체와 변경사항, 트랜잭션 관리 |
| SessionFactory | 세션을 생성하는 팩토리 |
| Base | ORM 모델의 공통 기반 클래스 |
| `Base.metadata` | 등록된 테이블과 컬럼 정보 |
| PK(Primary Key) | 행을 고유하게 식별하는 기본 키 |
| FK(Foreign Key) | 다른 테이블의 행을 참조하는 외래 키 |

### 관계형 데이터베이스 구조

헬스케어 프로젝트에서 사용한 관계의 예이다.

```mermaid
erDiagram
    PATIENTS ||--o{ MEDICAL_RECORDS : has
    MEDICAL_RECORDS ||--o{ XRAY_IMAGES : contains
    MEDICAL_RECORDS ||--o{ AI_ANALYSIS_RESULTS : has
    USERS o|--o{ XRAY_IMAGES : uploads
```

- `patients`: 환자 정보
- `medical_records`: 환자별 진료기록
- `xray_images`: 영상 파일 경로와 관련 ID
- `ai_analysis_results`: 모델 예측 결과 및 히트맵 경로
- `users`: 사용자 계정 및 권한

외래 키의 `CASCADE`는 부모 행 삭제 시 관련 행을 함께 삭제하는 데 사용되고, `SET NULL`은 참조를 null로 변경한다. SQLite에서는 외래 키 제약을 적용하려면 연결별로 `PRAGMA foreign_keys=ON`을 설정해야 한다.

### 동기 DB와 비동기 DB 연결

| 구분 | 동기 | 비동기 |
| --- | --- | --- |
| SQLite URL | `sqlite:///./app.db` | `sqlite+aiosqlite:///./app.db` |
| 엔진 | `create_engine()` | `create_async_engine()` |
| 세션 팩토리 | `sessionmaker()` | `async_sessionmaker()` |
| 세션 | `Session` | `AsyncSession` |
| 컨텍스트 | `with` | `async with` |

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

async_engine = create_async_engine("sqlite+aiosqlite:///./app.db")
AsyncSessionFactory = async_sessionmaker(
    bind=async_engine,
    autoflush=False,
    expire_on_commit=False,
)
```

`aiosqlite`는 SQLite 연산을 연결별 워커 스레드에 맡기고 비동기 인터페이스로 결과를 반환한다. 비동기 연결이 SQLite의 쓰기 잠금을 없애는 것은 아니다. 상대 DB 경로는 실행하는 현재 작업 폴더를 기준으로 해석된다.

### Alembic과 마이그레이션

마이그레이션은 데이터베이스 스키마의 변경 이력을 관리하고 실제 DB에 적용하는 과정이다. ORM 모델을 정의하는 것만으로 기존 DB의 스키마가 자동으로 변경되지는 않는다.

```bash
uv run alembic revision --autogenerate -m "create tables"
uv run alembic upgrade head
uv run alembic current
```

`revision --autogenerate`는 ORM 메타데이터와 DB의 차이를 바탕으로 리비전을 생성한다. 생성된 스크립트를 검토한 다음 `upgrade head`로 적용한다. `current`는 현재 적용된 리비전을 확인한다. 팀원이 작성한 리비전이 이미 있다면 새로 생성하지 않고 기존 리비전을 적용한다.

<a id="di"></a>
## 6. 의존성 주입과 트랜잭션

### Depends와 세션 관리

의존성 주입(Dependency Injection)은 함수가 필요로 하는 객체나 기능을 외부에서 제공하는 방식이다. FastAPI의 `Depends()`를 사용하면 DB 세션, 서비스 객체, 로그인 사용자 등을 공통으로 공급할 수 있다.

```python
async def get_async_session():
    async with AsyncSessionFactory() as session:
        yield session

@app.get("/posts", response_model=list[PostResponse])
async def get_posts(session=Depends(get_async_session)):
    result = await session.execute(select(Post))
    return result.scalars().all()
```

세션을 생성하고 `yield`로 전달한 뒤 의존성 범위가 종료될 때 컨텍스트가 세션을 정리한다. `yield` 자체가 commit을 의미하는 것은 아니다. 독립적으로 동시에 실행되는 DB 태스크는 각각 별도의 AsyncSession을 사용해야 한다.

### SQLAlchemy 세션 메서드

| 메서드(AsyncSession 기준) | 역할 |
| --- | --- |
| `session.add(obj)` | 객체를 세션에 등록 |
| `await session.execute(stmt)` | SQL 실행 |
| `result.scalars().all()` | 조회 결과에서 ORM 객체 목록 추출 |
| `await session.flush()` | 변경사항을 현재 DB 트랜잭션에 전달 |
| `await session.commit()` | 트랜잭션 확정 |
| `await session.refresh(obj)` | DB에서 객체 상태 다시 조회 |
| `await session.delete(obj)` | 객체를 삭제 대상으로 지정 |
| `await session.rollback()` | 확정하지 않은 트랜잭션 취소 |

**add와 delete의 await 차이:** `add()`는 객체를 세션에 등록하는 동기 메서드이다. `AsyncSession.delete()`는 관계된 객체를 조회하는 등 I/O가 필요할 수 있으므로 비동기 메서드이다. 실제 INSERT와 DELETE는 일반적으로 flush 또는 commit에서 수행된다.

```python
new_post = Post(title=body.title, content=body.content)
session.add(new_post)
await session.commit()
```

### flush, commit, refresh

`flush()`는 SQL을 실행하여 생성된 PK를 얻을 수 있게 하지만 트랜잭션을 확정하지 않는다. `commit()`은 DB 변경을 확정하고, `refresh()`는 DB에 저장된 데이터를 다시 읽어 객체를 갱신한다.

```python
# 진료기록과 X-ray 정보를 같은 트랜잭션에 저장하는 개념 예제
try:
    session.add(record)
    await session.flush()  # record.id 확보
    session.add(XrayImage(record_id=record.id, image_url=image_url))
    await session.commit()
except Exception:
    await session.rollback()
    raise
```

`autoflush=False`는 일부 조회 전 자동 flush를 비활성화하지만 commit 시 필요한 flush까지 막지는 않는다. `expire_on_commit=False`는 commit 뒤 이미 로드한 속성을 만료시키지 않는다. 아직 읽지 않은 데이터나 서버 기본값은 필요에 따라 명시적으로 조회한다.

<a id="async"></a>
## 7. 동기·비동기 프로그래밍

### 동기와 비동기의 차이

동기 방식은 호출한 작업의 결과가 나올 때까지 해당 실행 흐름에서 기다린다. 비동기 방식은 I/O를 기다리는 동안 실행권을 양보하여 다른 작업을 진행할 수 있다.

```python
import time

def task():
    time.sleep(2)

task()
task()
task()
# 순차 대기: 약 6초
```

```python
import asyncio

async def task():
    await asyncio.sleep(2)

async def main():
    await asyncio.gather(task(), task(), task())

asyncio.run(main())
# 대기가 겹치므로 이상적으로 약 2초
```

비동기는 개별 작업의 실행 속도를 높이는 것이 아니라, 대기 시간을 효율적으로 활용하여 전체 처리 효율을 높이는 방식이다.

```text
동기    A [대기 2초] → B [대기 2초] → C [대기 2초]
비동기  A [대기 2초]
        B [대기 2초]  → 함께 완료
        C [대기 2초]
```

### 코루틴과 이벤트 루프

| 개념 | 의미 |
| --- | --- |
| `async def` | 코루틴 함수 정의. 호출 시 코루틴 객체 생성 |
| `await` | awaitable의 결과를 기다리고 실제 대기 시 실행권을 양보할 수 있음 |
| `asyncio.run()` | 이벤트 루프를 관리하며 메인 코루틴 실행 |
| `asyncio.gather()` | 여러 awaitable을 함께 진행하고 결과를 모음 |
| 이벤트 루프 | 실행 가능한 태스크와 I/O 완료 등을 관리 |
| 스레드풀 | 동기·블로킹 함수를 별도 워커 스레드에서 처리 |
| 동시성 | 여러 작업의 진행 시간이 겹치는 성질 |
| 병렬성 | 여러 연산이 실제 같은 순간에 실행되는 성질 |

`async def` 안에 `await`를 연속해서 작성하는 것만으로 여러 작업이 동시에 실행되는 것은 아니다. 독립적인 작업을 동시에 진행하려면 `gather()` 등으로 스케줄해야 한다.

### return, yield, await 비교

| 문법 | 역할 |
| --- | --- |
| `return` | 함수 실행을 종료하고 결과 반환 |
| `yield` | 값을 전달하고 이후 재개할 실행 지점을 유지 |
| `await` | 비동기 작업의 완료와 결과를 기다림 |

### FastAPI의 동기·비동기 처리

| 호출 형태 | 실행 방식 |
| --- | --- |
| 일반 `def` 라우터·동기 의존성 | FastAPI가 워커 스레드에서 호출 |
| `async def` + 비동기 I/O | 이벤트 루프에서 실행하며 실제 대기 중 다른 태스크 진행 가능 |
| `async def` 내부의 동기 함수 직접 호출 | 현재 이벤트 루프를 막을 수 있음 |
| `await run_in_threadpool(func, ...)` | 동기 함수를 워커에 위임하고 결과를 비동기로 기다림 |

```python
from starlette.concurrency import run_in_threadpool

result = await run_in_threadpool(predictor.predict, image_path)
```

`time.sleep()` 같은 동기 함수에 단순히 await를 붙여도 비동기 함수로 바뀌지 않는다. 타이머에는 `asyncio.sleep()`을 사용한다. CPU 연산을 스레드에 위임하는 목적은 이벤트 루프의 블로킹을 줄이는 것이며, 모델 추론 속도나 병렬 처리량을 자동으로 보장하지 않는다.

<a id="lifecycle"></a>
## 8. Lifespan, app.state와 BackgroundTasks

### Lifespan과 app.state

Lifespan은 애플리케이션 시작 시 필요한 자원을 초기화하고 종료 시 정리하는 생명주기이다. `yield` 앞에서 초기화하고 뒤에서 정리한다.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_model()
    yield
    # 필요하면 모델 및 연결 자원 정리

app = FastAPI(lifespan=lifespan)

@app.get("/model-info")
def model_info(request: Request):
    model = request.app.state.model
    return {"loaded": model is not None}
```

`load_model()`은 실제 모델 로딩 함수로 대체하는 개념 예제이다. `app.state`는 애플리케이션 인스턴스에 모델이나 공통 자원을 저장하는 공간이다. 요청마다 모델을 다시 로딩할 필요가 없지만 워커 프로세스 사이의 메모리를 자동으로 공유하지는 않는다.

### BackgroundTasks

FastAPI의 `BackgroundTasks`는 HTTP 응답이 전송된 뒤 실행할 작업을 등록한다. 게시글 생성 이후 알림을 처리하는 경우처럼 응답에 작업 결과가 필요하지 않을 때 활용한다.

```python
from fastapi import BackgroundTasks

@app.post("/notify", status_code=202)
async def notify(background_tasks: BackgroundTasks):
    background_tasks.add_task(send_email, ["example@example.com"])
    return {"message": "알림 작업 등록"}
```

`send_email`은 개인 실습에서 `time.sleep()`과 출력으로 알림을 모의 실행한 함수이다. `add_task()`는 작업을 등록하는 동기 메서드이므로 await하지 않는다.

| 구분 | Threadpool | BackgroundTasks |
| --- | --- | --- |
| 목적 | 블로킹 함수를 별도 스레드에 위임 | 응답 후 작업 수행 |
| 결과 대기 | `await run_in_threadpool()`로 대기 | 응답을 먼저 전송 |
| 활용 | AI 추론 결과 반환 | 알림, 후처리 |

동기 백그라운드 함수는 스레드풀에서 실행될 수 있다. `BackgroundTasks`는 서버 프로세스 내부 기능이며 작업의 영속 저장이나 실패 시 재시도를 자동으로 보장하지 않는다. AnyIO의 `limiter.total_tokens = 200`은 기본 스레드 제한 토큰 수를 설정하는 것이며 200개의 스레드나 DB 연결을 미리 만드는 것은 아니다.

<a id="auth"></a>
## 9. 인증과 인가

### Authentication과 Authorization

- **인증(Authentication)**: 사용자가 누구인지 확인하는 과정.
- **인가(Authorization)**: 인증된 사용자가 특정 기능을 이용할 권한이 있는지 확인하는 과정.

인증에 실패하면 일반적으로 401, 로그인했지만 접근 권한이 부족하면 403을 반환한다.

### 비밀번호 해싱

비밀번호는 평문 그대로 저장하지 않고 Argon2 등 비밀번호 해싱 알고리즘으로 처리하여 저장한다. 로그인 시 입력된 비밀번호와 저장된 해시를 검증한다. 해싱은 원래 비밀번호를 복호화하기 위한 암호화와 다르다.

### JWT와 토큰

JWT(JSON Web Token)는 인증 정보를 전달하는 토큰 형식이다. 일반적인 서명 JWT는 Header, Payload, Signature로 구성된다. 서명은 위변조 검증에 사용되며 Payload를 암호화한다는 의미는 아니다.

| 토큰 | 역할 |
| --- | --- |
| Access Token | 인증이 필요한 API 호출에 사용. 비교적 짧은 유효기간 |
| Refresh Token | Access Token 갱신에 사용. 비교적 긴 유효기간 |

```text
로그인 → 비밀번호 검증 → Access Token / Refresh Token 발급
      → Bearer 토큰으로 API 호출 → 토큰 검증 → 사용자 및 권한 확인
      → Access Token 만료 시 Refresh Token으로 재발급
```

실습 프로젝트는 access token을 응답 본문으로, refresh token을 HttpOnly 쿠키로 전달한다. HttpOnly 쿠키는 JavaScript에서 직접 읽지 못하게 한다. HTTPS 배포에서는 Secure 설정을 적용하고, JWT 비밀 키는 환경변수로 관리한다.

### 권한 관리와 의존성

| 의존성 | 역할 |
| --- | --- |
| `get_current_user` | 유효한 access token과 활성 사용자 확인 |
| `require_admin` | 관리자 권한 확인 |
| `require_approved` | 승인된 사용자 확인 |
| `require_medical` | 의료진 접근 조건 확인 |

`PENDING`, `STAFF`, `ADMIN`처럼 역할을 구분해 기능별 접근 권한을 적용할 수 있다. 사용자 ID가 포함된 토큰을 검증한 뒤 DB에서 현재 사용자의 계정 상태와 권한을 확인하는 것이 중요하다. 토큰의 유효기간이 남아 있어도 삭제되거나 비활성화된 계정은 접근이 제한될 수 있다.

<a id="files"></a>
## 10. 파일 업로드와 데이터 관리

파일과 텍스트를 하나의 요청으로 전송할 때는 `multipart/form-data`를 사용한다. FastAPI에서는 `UploadFile`, `File()`, `Form()`으로 입력을 받을 수 있다.

```python
from fastapi import File, Form, UploadFile

@app.post("/upload")
async def upload(chart_number: str = Form(...), image: UploadFile = File(...)):
    return {"chart_number": chart_number, "filename": image.filename}
```

위 예제는 입력 형식을 설명하며 실제 파일을 저장하지는 않는다.

```text
파일 업로드 → 입력 및 파일 검증 → 파일 저장 → DB에 경로와 관련 ID 저장
```

X-ray와 Heatmap 같은 이미지 데이터는 파일로 저장하고 DB에는 URL, 진료기록 ID 등 관련 정보를 기록할 수 있다. 파일 시스템의 변경은 DB 트랜잭션에 자동으로 포함되지 않으므로 DB 저장 실패 시 파일 정리, 레코드 삭제 시 관련 파일 삭제 등을 별도로 고려해야 한다.

실제 의료 서비스에서는 파일 형식과 크기뿐 아니라 접근 권한과 개인정보 보호가 중요하다. 파일을 단순히 `StaticFiles`로 공개하는 방식만으로는 환자별 접근 권한을 보장할 수 없다.

<a id="serving"></a>
## 11. AI 모델 서빙

모델 학습은 데이터를 이용해 모델 가중치를 최적화하는 과정이고, 모델 서빙은 학습된 모델을 서비스에서 호출할 수 있도록 구성하는 과정이다.

```mermaid
flowchart TD
    A[입력 이미지] --> B[이미지 전처리]
    B --> C[학습된 모델 추론]
    C --> D[출력 점수와 확률 계산]
    D --> E[임계값 판정]
    E --> F[결과 저장 및 API 응답]
```

### PyTorch 모델 추론

| 개념 | 역할 |
| --- | --- |
| `state_dict` | 모델의 학습된 파라미터 및 버퍼 |
| `load_state_dict()` | 가중치를 모델 구조에 적용 |
| `model.eval()` | Dropout, BatchNorm 등을 평가 모드로 전환 |
| `torch.no_grad()` / `torch.inference_mode()` | 추론 시 불필요한 자동 미분 처리 감소 |
| 이미지 전처리 | 학습 시의 입력 크기, 채널, 픽셀 처리 방식과 일치시킴 |

X-ray 폐렴 분류 예제는 흑백 1채널, 128×128 입력을 받아 정상과 폐렴 클래스의 점수를 출력한다.

```python
model.eval()
with torch.inference_mode():
    logits = model(image_tensor)
    probs = torch.softmax(logits, dim=1)
    pneumonia_prob = probs[0, 1].item()

is_pneumonia = pneumonia_prob >= 0.5
```

Softmax는 클래스별 점수를 합이 1인 값으로 변환한다. 이진 분류에서 임계값을 낮추면 양성으로 예측되는 데이터가 증가한다. Recall이 높아질 수 있지만 FP도 늘어날 수 있다.

### Confidence와 평가 지표

실습에서 confidence는 예측한 클래스에 대한 모델의 확신도를 의미한다. 음성으로 분류했다면 정상 클래스의 확률을 반환할 수 있으므로 confidence가 항상 폐렴 클래스 확률인 것은 아니다. 또한 softmax 확률을 실제 환자의 임상적 질병 확률로 곧바로 해석할 수 없다.

| 지표 | 계산 | 의미 |
| --- | --- | --- |
| Recall | TP / (TP + FN) | 실제 양성 중 올바르게 찾아낸 비율 |
| Precision | TP / (TP + FP) | 양성 예측 중 실제 양성의 비율 |
| Accuracy | (TP + TN) / 전체 | 전체 예측 중 올바른 비율 |
| Specificity | TN / (TN + FP) | 실제 음성 중 올바르게 찾아낸 비율 |

### Grad-CAM

Grad-CAM은 합성곱 신경망의 특징 맵과 특정 클래스 점수에 대한 기울기를 활용하여 모델 판단과 관련된 영역을 시각화하는 기법이다. 실제 병변 위치를 확정하는 검출·분할 결과와는 다르다. 따라서 모델 평가 결과와 함께 참고 자료로 해석해야 한다. 일반 추론에서는 gradient 계산을 끄지만 Grad-CAM을 계산할 때에는 필요한 gradient를 활성화해야 한다.

### 모델 재사용과 예측 결과 캐싱

서버 시작 시 모델을 미리 로딩하거나 캐시된 모델 인스턴스를 재사용하면 요청마다 발생하는 초기화 비용을 줄일 수 있다. 이는 이전 예측 결과를 DB에서 재사용하는 것과는 다른 개념이다.

| 구분 | 모델 인스턴스 재사용 | 예측 결과 재사용 |
| --- | --- | --- |
| 재사용 대상 | 메모리의 학습된 모델 | DB에 저장된 이전 분석 결과 |
| 목적 | 모델 로딩 비용 감소 | 동일 조건의 중복 추론 감소 |

실습 프로젝트는 `record_id`와 모델 이름(`ai_model`)이 같은 결과가 있으면 이를 재사용한다. 모델 버전과 판정 임계값은 결과 재사용 기준에 포함된다. 순차 요청에서 결과를 재사용하는 것만으로 동시 요청의 중복 저장까지 자동으로 방지하는 것은 아니다.

<a id="llm"></a>
## 12. LLM과 스트리밍 응답

### 로컬 LLM

GGUF는 모델 가중치와 메타데이터 등을 저장하는 파일 형식이다. `llama-cpp-python`은 호환되는 로컬 모델을 Python에서 불러와 텍스트 생성에 사용할 수 있다.

```python
from llama_cpp import Llama

llm = Llama(model_path="./models/model.gguf", n_ctx=4096)
```

`model_path`는 모델 파일 경로이고 `n_ctx`는 컨텍스트 크기 설정이다. 실제 모델 로딩 시 모델 파일과 설치 환경이 필요하다. 모델 객체는 lifespan과 `app.state`를 활용하여 재사용할 수 있다.

### OpenAI API

외부 모델 API를 이용하면 로컬에 모델 가중치를 직접 보관하고 실행하지 않아도 모델 요청을 처리할 수 있다. API 키는 환경변수나 `.env`에서 관리한다. `AsyncOpenAI`는 비동기 클라이언트로서 외부 API의 응답을 기다리는 동안 이벤트 루프의 다른 작업을 진행할 수 있게 한다.

Pydantic 모델을 이용한 구조화 출력은 응답을 정해진 데이터 형식에 맞추는 방법이다. 스트리밍 중 수신하는 텍스트 조각과 최종적으로 완성된 구조화 객체는 구분해야 한다.

### StreamingResponse

일반 응답은 결과가 모두 준비되면 반환하지만, 스트리밍은 결과의 일부가 준비되는 대로 전달한다. LLM 서비스에서는 생성되는 토큰이나 텍스트 조각을 화면에 순차적으로 표시할 수 있다.

```python
from fastapi.responses import StreamingResponse

@app.get("/stream-example")
def stream_example():
    def generate():
        yield "첫 번째 조각\n"
        yield "두 번째 조각\n"
    return StreamingResponse(generate(), media_type="text/plain")
```

`yield`를 이용하여 한 번에 모든 결과를 반환하지 않고 반복적으로 응답 조각을 생성한다. 비동기 모델 API에서는 `async for`로 스트림 이벤트를 소비할 수 있다.

SSE(Server-Sent Events)는 서버에서 클라이언트로 이벤트를 전송하는 형식이다. `text/event-stream` MIME 타입 지정만으로 올바른 SSE 이벤트가 만들어지지 않으며 `data:` 행과 빈 줄 등 이벤트 형식도 맞춰야 한다. 스트리밍은 첫 응답을 빨리 보여 줄 수 있지만 모델의 전체 생성 시간이 반드시 줄어드는 것은 아니다.

<a id="frontend"></a>
## 13. 프론트엔드와 API 연동

프론트엔드는 화면과 사용자 입력을 처리하고, 백엔드는 데이터 검증과 업무 로직, 데이터베이스 접근, 모델 추론 등을 담당한다. 두 계층은 HTTP API를 통해 연결된다.

```text
사용자 입력 → JavaScript fetch → FastAPI → DB / AI 모델
           ← 화면 갱신 ← JSON 또는 스트리밍 응답
```

### API 계약과 데이터 변환

프론트엔드와 백엔드는 URL, HTTP 메서드, 필드 이름, 타입, 응답 구조와 오류 처리 규칙이 일치해야 한다. 서로 다른 템플릿을 연결할 때는 API 호출 모듈에서 값을 변환할 수 있다.

| 화면 데이터 | 백엔드 데이터 |
| --- | --- |
| `staff` | `STAFF` |
| `male` | `M` |
| `phone_number` | `phone` |
| 백분율 표시 | confidence 0~1 |

```javascript
const response = await fetch('/api/v1/patients', {
    headers: { Authorization: `Bearer ${token}` }
});
if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
}
const patients = await response.json();
```

### 정적 파일과 SPA

`StaticFiles`는 JavaScript, CSS, 이미지 등 정적 파일을 제공하는 데 사용한다. SPA(Single Page Application)는 하나의 HTML 진입점에서 JavaScript가 화면 전환을 관리하는 구조이다. 화면 경로를 처리하는 포괄 라우트는 구체적인 API 경로 뒤에 등록하고 API·문서·파일 요청을 가로채지 않도록 한다.

### 브라우저 인증 상태와 API 확인

로그아웃 및 회원탈퇴에서는 서버의 인증 처리와 클라이언트의 로그인 상태 초기화가 모두 필요하다. 브라우저 메모리 상태, localStorage, refresh 쿠키 등 사용 중인 상태를 각각 고려해야 한다. 개발자 도구의 Network 탭에서는 요청 URL, 메서드, Headers, Payload, 응답 상태 코드 및 응답 데이터를 확인할 수 있다. Swagger에서 API가 성공하더라도 화면 연동까지 정상이라는 의미는 아니다.

<a id="git"></a>
## 14. Git과 GitHub Flow

Git은 소스 코드의 변경 이력을 관리하는 버전 관리 시스템이고 GitHub는 Git 저장소를 기반으로 협업하는 플랫폼이다. GitHub Flow는 main 브랜치를 기준으로 작업 브랜치를 생성하고, Pull Request를 통해 변경사항을 검토한 뒤 병합하는 협업 방식이다.

```text
main → 작업 브랜치 → 코드 작성 → commit → push → PR → review → merge
```

| 명령어 | 역할 |
| --- | --- |
| `git status` | 현재 변경사항과 브랜치 상태 확인 |
| `git fetch origin` | 원격 저장소의 변경 이력 가져오기 |
| `git pull origin main` | 원격 main 가져오기 및 현재 브랜치에 통합 |
| `git switch -c feature/example` | 새 작업 브랜치 생성 및 이동 |
| `git add <파일>` | 커밋할 변경사항 스테이징 |
| `git commit -m "메시지"` | 변경 이력 기록 |
| `git push -u origin feature/example` | 작업 브랜치를 원격에 업로드하고 추적 설정 |
| `git merge origin/main` | 가져온 원격 main 변경사항 통합 |

Merge conflict는 서로 다른 변경사항을 Git이 자동으로 통합할 수 없을 때 발생한다. 충돌 내용을 확인하고 필요한 변경사항을 보존하도록 수정한 뒤 테스트하고 커밋한다. `.env`, 로컬 DB 파일, 가상환경 등 개인 환경의 파일은 협업 저장소에 포함하지 않도록 관리한다.