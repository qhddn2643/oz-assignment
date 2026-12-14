# Docker를 활용한 웹 서비스 배포

## 1. Docker 기본 개념

팀원마다 Python이나 라이브러리 버전이 다르면 같은 코드도 다르게 동작할 수 있다. Docker는 애플리케이션과 실행에 필요한 환경을 이미지로 묶어 이러한 환경 차이를 줄여 준다.

| 개념 | 설명 |
| --- | --- |
| Docker Desktop | Docker 설치, 실행 및 관리를 지원하는 도구 |
| Dockerfile | 이미지를 생성하기 위한 명령을 정의한 파일 |
| Image | 애플리케이션과 실행 환경을 포함하는 읽기 전용 파일 묶음 |
| Container | 이미지를 기반으로 생성되는 격리된 실행 환경 |
| Docker Compose | 여러 컨테이너의 실행 구성을 함께 관리하는 도구 |

```mermaid
flowchart LR
    A[Dockerfile] -->|docker build| B[Image]
    B -->|docker run| C[Container]
    C --> D[애플리케이션 실행]
```

이미지 하나로 여러 컨테이너를 만들 수 있다. 컨테이너를 중지하는 것과 삭제하는 것은 다르다. 중지한 컨테이너는 다시 시작할 수 있지만, 삭제하면 컨테이너의 쓰기 영역도 함께 사라진다.

## 2. Dockerfile

Dockerfile에는 어떤 이미지에서 시작할지, 어떤 패키지를 설치할지, 마지막에 어떤 명령을 실행할지 적는다. 실습에서는 API와 Worker에 필요한 패키지가 달라 Dockerfile도 따로 관리한다.

### API Dockerfile

`api/Dockerfile`

```dockerfile
FROM python:3.14-slim
WORKDIR /app
COPY main.py main.py
COPY connection.py connect
RUN pip install "fastapi[standard]" sqlalchemy pymysql cryptography redis
CMD ["fastapi", "run", "--reload"]
```

API는 Python 3.14-slim 이미지에 웹 서버와 DB·Redis 연결에 필요한 패키지를 설치한다. 컨테이너가 시작되면 `fastapi run --reload`로 서버를 실행한다. `--reload`는 소스 코드가 바뀌었을 때 서버를 자동으로 다시 로드하는 개발용 옵션이다.

여기서 `COPY connection.py connect`는 파일을 `/app/connect`라는 이름으로 복사한다. 현재 Compose 설정에서는 호스트의 API 폴더를 `/app`에 연결하기 때문에 `connection.py`에 접근할 수 있다. 바인드 마운트 없이 이미지만 사용해 `connection` 모듈을 불러오려면 `COPY connection.py connection.py`처럼 파일명을 유지해야 한다.

### Worker Dockerfile

`worker/Dockerfile`

```dockerfile
FROM python:3.14
WORKDIR /app
COPY . .
RUN pip install llama-cpp-python redis
CMD ["python", "-u", "main.py"]
```

Worker에는 모델 추론에 필요한 `llama-cpp-python`과 작업을 주고받기 위한 `redis` 패키지를 설치한다. `python -u`는 표준 출력과 표준 오류의 버퍼링을 비활성화하는 옵션으로, 로그를 바로 확인할 때 유용하다.

| 지시어 | 역할 |
| --- | --- |
| `FROM` | 베이스 이미지 지정 |
| `WORKDIR` | 이미지 및 컨테이너 내부의 작업 디렉터리 설정 |
| `COPY` | 빌드 컨텍스트의 파일을 이미지 내부로 복사 |
| `RUN` | 이미지 빌드 과정에서 명령 실행 |
| `CMD` | 컨테이너 시작 시 실행할 기본 명령 지정 |

`COPY . .`에서 두 점은 서로 다른 위치를 가리킨다. 첫 번째 `.`은 빌드 컨텍스트(Worker의 경우 `./worker`)이고, 두 번째 `.`은 이미지 내부의 작업 디렉터리인 `/app`이다. 특히 `RUN`은 이미지를 만들 때, `CMD`는 컨테이너를 시작할 때 실행된다는 차이가 중요하다.

강의에서는 Python 3.13과 `requirements.txt`를 사용했고, 실습에서는 Python 3.14 이미지에 패키지를 직접 설치했다. 같은 환경을 더 안정적으로 재현하려면 패키지 버전도 함께 고정하는 것이 좋다.

### .dockerignore

`.dockerignore`는 빌드 컨텍스트에서 제외할 파일이나 폴더를 지정하는 파일이다. 대용량 모델 파일처럼 이미지에 직접 넣을 필요가 없는 파일을 제외할 때 사용한다.

`worker/.dockerignore`

```text
models/
```

Worker 폴더에 이 파일을 두면 `models/`가 이미지 빌드에 포함되지 않는다. 실행할 때는 호스트의 `worker/models/`에 모델 파일이 있다면 바인드 마운트로 접근할 수 있다. 실제 모델을 불러오는 코드는 아직 구현 전이다.

## 3. Docker 기본 명령어

### 단일 컨테이너 실행 예제

```bash
# 호스트에서 Python 컨테이너 실행
docker run -it python:3.10-slim bash

# 컨테이너 내부에서 실행
python --version
python -c "print('Hello, World')"
exit
```

| 명령어 | 설명 |
| --- | --- |
| `docker build -t myapp .` | 현재 빌드 컨텍스트로 이미지 빌드 |
| `docker run -p 8000:8000 -d --rm myapp` | 포트 연결, 백그라운드 실행, 종료 시 자동 삭제 |
| `docker images` | 이미지 목록 확인 |
| `docker ps` | 실행 중인 컨테이너 확인 |
| `docker ps -a` | 중지된 컨테이너를 포함한 전체 목록 확인 |
| `docker stop <컨테이너>` | 컨테이너 중지 |
| `docker start <컨테이너>` | 중지된 컨테이너 시작 |
| `docker rm <컨테이너>` | 중지된 컨테이너 삭제 |
| `docker rmi <이미지>` | 이미지 삭제 |
| `docker logs <컨테이너>` | 컨테이너 로그 확인 |
| `docker exec -it <컨테이너> bash` | 실행 중인 컨테이너 내부에서 bash 실행 |

위 `myapp` 명령은 Dockerfile이 있는 디렉터리에서 이미지를 만들어 실행하는 예제다.

## 4. Docker Compose

API, DB, Redis, Worker를 하나씩 실행하고 연결하면 관리할 설정이 많아진다. Docker Compose는 각 서비스의 실행 방법과 네트워크, 포트, 저장소를 YAML 파일 하나로 관리할 수 있게 해 준다.

### 실습 프로젝트 구조

실습 파일을 Compose 설정에 맞춰 배치하면 다음과 같은 구조가 된다.

```text
project/
├── docker-compose.yml
├── api/
│   ├── Dockerfile
│   ├── main.py
│   └── connection.py
└── worker/
    ├── Dockerfile
    ├── main.py
    └── .dockerignore
```

### docker-compose.yml

```yaml
services:
  api:
    build: ./api
    ports:
      - "9000:8000"
    volumes:
      - ./api:/app
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: fastapi
    volumes:
      - local_db:/var/lib/mysql
  redis:
    image: redis:8
  worker:
    build: ./worker
    volumes:
      - ./worker:/app

volumes:
  local_db:
```

| 서비스 | 역할 |
| --- | --- |
| `api` | FastAPI 서버, HTTP 요청 수신 및 Redis 작업 등록 |
| `db` | MySQL 데이터베이스 |
| `redis` | 작업 대기열 및 결과 전달에 사용할 메시징 서비스 |
| `worker` | AI 모델 추론을 담당할 프로세스 |

```mermaid
flowchart LR
    C[클라이언트] --> API
    subgraph Compose[Docker Compose]
        API[FastAPI] -->|LPUSH| R[(Redis)]
        API -.->|DB 조회 예제| DB[(MySQL)]
        R -.->|작업 전달 예정| W[Worker]
        W -.->|결과 발행 예정| R
        R -.->|결과 수신 예정| API
    end
```

실선은 현재 설정과 코드에 있는 연결이고, 점선은 강의의 DB 조회 예제와 앞으로 연결할 추론 흐름이다.

| 설정 | 설명 |
| --- | --- |
| `services` | 실행할 서비스 정의 |
| `build` | 이미지 빌드 경로 지정 |
| `image` | 사용할 이미지 지정 |
| `ports` | 호스트와 컨테이너의 포트 연결 |
| `environment` | 환경변수 설정 |
| `volumes` | 데이터 및 파일 저장 공간 연결 |
| `depends_on` | 서비스 시작 의존성 설정 |

강의에서 다룬 `depends_on`은 서비스의 시작 순서를 지정하는 설정이다. 현재 실습 YAML에는 이 설정이 없다. DB나 Redis가 먼저 시작되더라도 바로 연결할 수 있는 상태라는 보장은 없으므로, 필요한 경우 healthcheck나 연결 재시도도 함께 고려해야 한다.

### Compose 명령어

| 명령어 | 설명 |
| --- | --- |
| `docker compose up -d` | 서비스 일괄 실행 |
| `docker compose up -d --build` | 이미지 빌드 후 실행 |
| `docker compose down` | 서비스 컨테이너 및 기본 네트워크 제거 |
| `docker compose ps -a` | 종료된 서비스 컨테이너까지 확인 |
| `docker compose logs -f` | 실시간 로그 확인 |
| `docker compose exec <서비스> <명령>` | 실행 중인 서비스 내부에서 명령 실행 |
| `docker compose up --scale worker=2` | Worker를 두 개로 설정하여 실행 |

## 5. Docker 네트워크와 포트 매핑

Compose로 서비스를 실행하면 기본 네트워크가 만들어진다. 같은 네트워크에 연결된 컨테이너는 IP 주소를 직접 지정하지 않고 서비스 이름으로 서로 통신할 수 있다.

```yaml
ports:
  - "9000:8000"
```

`9000:8000`에서 왼쪽은 내 컴퓨터의 포트, 오른쪽은 API 컨테이너 내부의 포트다.

```mermaid
flowchart LR
    H["호스트: localhost:9000"] -->|9000:8000| A["FastAPI: api:8000"]
    A -.->|DB 조회 예제| D["MySQL: db:3306"]
    A -->|작업 등록| R["Redis: redis:6379"]
```

브라우저에서는 `http://localhost:9000/docs`로 Swagger UI에 접속한다(API가 정상적으로 실행된 경우). 반면 API 컨테이너 안에서 `localhost`는 API 컨테이너 자신을 뜻한다. 그래서 MySQL은 `db:3306`, Redis는 `redis:6379`로 연결한다. 현재 실습처럼 API 포트만 호스트에 공개해도 DB와 Redis는 내부 네트워크를 통해 사용할 수 있다.

## 6. FastAPI와 MySQL 연결

FastAPI가 MySQL의 데이터를 읽거나 저장하려면 DB 연결이 필요하다. 실습에서는 SQLAlchemy로 세션과 연결을 관리하고 PyMySQL로 MySQL과 통신한다.

### connection.py

`api/connection.py`

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DATABASE_URL = "mysql+pymysql://root:password@db:3306/fastapi"

engine = create_engine(DATABASE_URL)

SessionFactory = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
    expire_on_commit=False,
)
```

연결 문자열의 `mysql`은 DB 종류, `pymysql`은 드라이버, `db`는 Compose 서비스 이름, 마지막의 `fastapi`는 DB 이름이다. 위 계정과 비밀번호는 수업용 설정이며, 실제 서비스에서는 환경변수나 시크릿으로 비밀번호를 관리하고 필요한 권한만 가진 계정을 사용하는 것이 좋다.

| 구성 요소 | 역할 |
| --- | --- |
| MySQL | 데이터 저장 및 관리 |
| PyMySQL | Python과 MySQL 사이의 통신 |
| SQLAlchemy | DB 연결, SQL 실행 및 ORM 지원 |
| Engine | 연결 및 커넥션 풀 관리 |
| Session | 데이터베이스 작업과 트랜잭션 관리 |
| SessionFactory | 세션 생성 |

```mermaid
flowchart LR
    A[FastAPI] --> S[SQLAlchemy Session]
    S --> E[Engine]
    E --> P[PyMySQL]
    P --> D[(MySQL)]
```

`create_engine()`으로 연결을 관리할 엔진을 만들고, `SessionFactory()`를 통해 세션을 생성한다. 실제 DB 연결은 쿼리를 실행해 확인할 수 있다. `with SessionFactory() as session:`을 사용하면 작업이 끝났을 때 세션을 닫을 수 있다.

### 사용자 조회 예제 (강의 내용)

강의에서는 MySQL에 테이블을 만들고 FastAPI로 사용자 목록을 조회하는 예제를 다뤘다. DB 이름만 현재 실습의 `fastapi`로 바꾸어 정리하면 다음과 같다. SQL은 빈 실습 DB에서 한 번 실행하는 예제다.

```bash
docker compose exec db mysql -u root -p
```

```sql
USE fastapi;
CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50)
);
INSERT INTO user (name) VALUES ('alex'), ('bob'), ('chris');
```

```python
# 기존 FastAPI app에 추가하는 강의 예제
from sqlalchemy import text
from connection import SessionFactory

@app.get("/users")
def get_users_handler():
    with SessionFactory() as session:
        rows = session.execute(text("SELECT * FROM user")).fetchall()
        users = [row._asdict() for row in rows]
    return {"users": users}
```

`MYSQL_DATABASE`는 MySQL을 처음 초기화할 때 DB를 생성하는 설정으로, `user` 테이블은 별도로 만들어야 한다. `SELECT 1`은 테이블 없이도 실행할 수 있어 연결 확인에 유용하다. `1146 Table ... doesn't exist` 오류가 발생하면 DB 이름과 테이블이 생성되었는지부터 확인하면 된다.

위 코드는 강의에서 다룬 DB 조회 예제다. 현재 `api/main.py`에는 `/users`가 없으며 `/llama`도 MySQL에 접근하지 않는다.

## 7. 데이터 영속성

컨테이너를 새로 만들었을 때 기존 데이터를 계속 사용하려면 저장 위치를 따로 관리해야 한다. Volume과 Bind Mount를 사용하면 컨테이너를 삭제해도 외부 저장소에 있는 데이터는 유지할 수 있다.

| 구분 | Named Volume | Bind Mount |
| --- | --- | --- |
| 관리 주체 | Docker | 호스트 파일 시스템 |
| 주요 용도 | DB 데이터 유지 | 소스 코드 및 파일 연결 |
| 실습 설정 | `local_db:/var/lib/mysql` | `./api:/app`, `./worker:/app` |
| 컨테이너 삭제 | 볼륨을 별도로 삭제하지 않으면 유지 | 호스트 파일 유지 |

```mermaid
flowchart LR
    subgraph Host[호스트 및 Docker 관리 저장소]
        A["./api"]
        W["./worker"]
        V[(local_db)]
    end
    subgraph Containers[컨테이너 내부]
        AC["api: /app"]
        WC["worker: /app"]
        DC["db: /var/lib/mysql"]
    end
    A <-->|Bind Mount| AC
    W <-->|Bind Mount| WC
    V <-->|Named Volume| DC
```

실습을 종료할 때 `docker compose down`을 사용하면 컨테이너는 제거되지만 `local_db` 볼륨은 기본적으로 남는다. 다시 실행할 때 같은 볼륨을 연결하면 기존 DB 데이터를 사용할 수 있다. 반대로 `down -v`는 이 볼륨까지 삭제하므로 DB 데이터를 남겨야 할 때는 주의해야 한다.

소스 코드를 수정할 때는 바인드 마운트로 변경 내용을 컨테이너에 연결하고 `--reload`로 서버를 다시 로드할 수 있다. 다만 Dockerfile에서 설치할 패키지를 바꿨다면 이미지를 다시 빌드해야 한다.

## 8. AI 모델 서빙과 동시성 문제

AI 모델 서빙은 학습된 모델을 서비스에서 사용할 수 있도록 실행하고, 요청이 들어오면 추론 결과를 반환하는 과정이다.

LLM은 추론할 때 KV Cache 등 이전 계산 결과를 활용한다. 요청별 상태가 제대로 분리되지 않은 모델을 여러 요청이 동시에 사용하면 문맥이 섞이거나 잘못된 응답이 나올 수 있다. 이러한 공유 상태의 충돌을 이해하기 위해 경쟁 상태(Race Condition)를 함께 살펴봤다.

| 개념 | 설명 |
| --- | --- |
| Concurrency | 여러 작업이 겹치는 시간 동안 진행되는 방식 |
| Parallelism | 여러 작업이 실제로 동시에 실행되는 방식 |
| Race Condition | 공유 상태에 대한 접근 순서에 따라 결과가 달라지는 문제 |
| Thread Safety | 여러 스레드에서 접근해도 올바르게 동작하는 특성 |
| KV Cache | 이전 토큰의 Key와 Value를 저장해 추론 계산을 줄이는 방식 |

### 동시성 문제 해결

API가 모델을 직접 호출하는 대신 요청을 Queue에 넣고, 별도의 Worker가 작업을 하나씩 꺼내 추론하도록 구성할 수 있다. 각 Worker가 자신의 모델 인스턴스를 한 번에 한 작업에만 사용하면 같은 모델 상태를 동시에 변경하는 문제를 피할 수 있다.

```mermaid
flowchart LR
    A[요청 A] --> API[FastAPI]
    B[요청 B] --> API
    C[요청 C] --> API
    API --> Q[Redis Queue]
    Q --> W[Worker]
    W --> M[모델 추론]
```

위 그림은 추론 처리까지 연결했을 때의 구조다. 현재 Worker는 작업을 반복해서 처리하는 부분을 구현하기 전 단계다.

## 9. Redis

Redis는 메모리 기반 데이터 저장소로 캐싱, 작업 대기열, 메시징 등에 사용된다. 이번 실습에서 Redis의 역할은 API와 Worker 사이에서 추론 작업과 결과를 주고받을 수 있게 하는 것이다.

### Queue

Queue는 바로 처리하지 못한 작업을 기다리게 하는 대기열이다. FIFO(First In, First Out)는 먼저 들어온 작업을 먼저 꺼내는 방식으로, 줄을 서는 것과 비슷하다.

```mermaid
flowchart LR
    Q0[빈 큐] -->|LPUSH A| Q1[A]
    Q1 -->|LPUSH B| Q2["B, A"]
    Q2 -->|BRPOP: A 꺼내기| Q3[B]
    Q3 -->|BRPOP: B 꺼내기| Q4[빈 큐]
```

| 명령어 | 설명 |
| --- | --- |
| `LPUSH` | 리스트 왼쪽에 데이터 삽입 |
| `RPUSH` | 리스트 오른쪽에 데이터 삽입 |
| `LPOP` | 왼쪽 데이터 제거 및 반환 |
| `RPOP` | 오른쪽 데이터 제거 및 반환 |
| `BRPOP` | 오른쪽 데이터 제거 및 반환, 데이터가 없으면 대기 |
| `LLEN` | 리스트 길이 확인 |
| `LINDEX` | 지정한 인덱스의 데이터 확인 |

왼쪽에 작업을 넣는 `LPUSH`와 오른쪽에서 꺼내는 `BRPOP`을 함께 사용하면 FIFO가 된다. 다만 Worker가 여러 개라면 먼저 꺼낸 작업이 반드시 먼저 끝나는 것은 아니다.

### Pub/Sub

Pub/Sub(Publish/Subscribe)은 특정 채널에 메시지를 발행하고, 그 채널을 구독하는 대상에게 메시지를 전달하는 방식이다.

| 구성 요소 | 설명 |
| --- | --- |
| Publisher | 메시지 발행 주체 |
| Subscriber | 메시지 구독 주체 |
| Channel | 메시지 전달 경로 |
| `PUBLISH` | 메시지 발행 |
| `SUBSCRIBE` | 채널 구독 |

```mermaid
flowchart LR
    W["Worker (Publisher)"] -->|PUBLISH| R[Redis Channel]
    R -->|메시지 전달| A["FastAPI (Subscriber)"]
```

이번 구조에서는 Queue로 추론할 작업을 보내고 Pub/Sub으로 추론 결과를 돌려받는다. Pub/Sub은 발행할 때 구독 중인 대상에게만 메시지를 전달하므로 API가 결과 채널을 먼저 구독한 뒤 작업을 등록해야 한다. 놓친 결과는 다시 전달되지 않으며, Worker가 큐에서 작업을 꺼낸 뒤 실패하는 경우에도 별도의 복구 처리가 필요하다.

## 10. Worker와 작업 식별자

Worker는 API와 별도로 실제 연산을 담당하는 프로세스다. 시작할 때 모델을 로드하고 큐에서 작업을 하나씩 꺼내 추론하는 과정을 반복하도록 구성할 수 있다.

### FastAPI 요청 및 작업 등록 코드

`api/main.py`

```python
import redis
import json
import uuid

from fastapi import FastAPI, Body

redis_client = redis.from_url(
    "redis://redis:6379",
    decode_responses=True,
)

app = FastAPI(title="도커 컨테이너 서버")

@app.post(
    "/llama",
    summary="Llama 호출 API",
)
def llama_chat_handler(
    user_prompt: str = Body(embed=True)
):
    # [0] 채널 구독(subscribe)
    task_id = str(uuid.uuid4())
    
    # [1] 대기열에 작업을 enqueue
    task = {
        "task_id": task_id, # 작업을 구분하는 식별자
        "prompt": user_prompt,
    }
    # task를 JSON으로 변환해서 대기열에 enqueue
    redis_client.lpush("task_queue", json.dumps(task))
    
    # [2] 채널에서 결과를 기다림(listen)
    # [3] 클라이언트에게 응답
    return
```

- `redis.from_url()` : Redis 연결을 위한 클라이언트 생성
- `decode_responses=True` : Redis의 바이트 응답을 문자열로 디코딩
- `Body(embed=True)` : `user_prompt` 키를 포함한 JSON 요청 본문 사용
- `uuid.uuid4()` : 작업별 식별자 생성
- `json.dumps()` : Python 딕셔너리를 JSON 문자열로 변환
- `lpush()` : `task_queue`에 작업 등록

`Body(embed=True)`를 사용했으므로 요청 본문은 다음과 같이 `user_prompt` 키를 가진 JSON 객체로 전달한다.

```json
{"user_prompt": "What is Docker?"}
```

API는 요청을 받으면 UUID를 생성하고 `task_id`와 `prompt`를 JSON 문자열로 바꿔 Redis에 저장한다. 같은 질문이 여러 번 들어와도 작업마다 다른 식별자를 사용하므로, 나중에 어떤 요청의 결과인지 구분할 수 있다.

### Worker 코드

`worker/main.py`

```python
print("Worker")

# [1] 기본 준비(모델 읽기)
# [2] 작업큐에서 작업을 dequeue
# [3] 추론
# [4] 결과를 publish

# [2]~[4] 반복
```

현재 Worker는 `Worker`라는 문구만 출력하고 종료한다. 코드의 주석을 보면 모델 로드 → 작업 꺼내기 → 추론 → 결과 발행 순서로 구현할 예정이다. API에서도 결과 채널 구독과 결과 수신은 아직 주석으로 남아 있다.

Compose에서는 다음 명령으로 Worker 컨테이너를 두 개로 설정할 수 있다. 실제로 여러 작업을 처리하려면 먼저 Worker의 추론 처리 루프가 구현되어야 한다.

```bash
docker compose up --scale worker=2
```

각 Worker가 별도의 모델을 로드하도록 구현하면 여러 작업을 병렬로 처리할 수 있다. 다만 모델 인스턴스마다 메모리가 필요하고, 작업이 끝나는 순서도 달라질 수 있다.

## 11. AI 모델 서빙 전체 흐름

### 강의에서 다룬 목표 아키텍처

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI
    participant R as Redis
    participant W as Worker
    Note over W: 모델 로드
    C->>A: 추론 요청
    A->>A: UUID 생성
    A->>R: 결과 채널 구독
    R-->>A: 구독 확인
    A->>R: LPUSH 작업 등록
    W->>R: BRPOP 작업 요청
    R-->>W: 작업 전달
    W->>W: 모델 추론
    W->>R: PUBLISH 추론 결과
    R-->>A: 결과 전달
    A->>R: 구독 정리
    A-->>C: 최종 응답
```

전체 흐름을 보면 API는 요청을 받고, Redis는 작업과 결과를 전달하며, Worker는 추론에 집중한다. `task_id`를 기준으로 요청과 결과를 연결하고, 결과가 오지 않을 경우를 대비해 대기 시간 제한과 실패 처리도 고려해야 한다.

### 현재 실습 코드의 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI
    participant R as Redis
    participant W as Worker
    Note over W: Worker 출력 후 종료
    C->>A: POST /llama
    A->>A: UUID 생성 및 JSON 변환
    A->>R: LPUSH task_queue
    R-->>A: 작업 등록 결과
    A-->>C: HTTP 200 / JSON null
    Note over R,W: 작업 소비 및 추론 미구현
```

현재 코드는 Redis에 작업을 넣는 단계까지만 작성되어 있다. 정상적으로 등록되면 API는 `null`을 반환하지만, 모델 추론이 완료됐다는 뜻은 아니다.

### 실습 확인 명령어

Docker Compose 실행부터 Redis 작업 확인까지 다시 복습할 때 사용할 명령어다. `api/`, `worker/`, `docker-compose.yml`이 있는 프로젝트 루트에서 실행한다.

```powershell
docker compose up -d --build
docker compose ps -a
docker compose logs api worker
docker compose exec redis LLEN task_queue
```

API와 Redis가 정상적으로 실행되면 PowerShell에서 요청을 보내고 큐에 어떤 작업이 들어가는지 확인할 수 있다.

```powershell
Invoke-RestMethod -Method Post -Uri 'http://localhost:9000/llama' -ContentType 'application/json' -Body '{"user_prompt":"What is Docker?"}'
docker compose exec redis LLEN task_queue
docker compose exec redis LINDEX task_queue 0
```

다른 작업을 넣거나 꺼내는 프로세스가 없다면 요청이 정상적으로 등록될 때 큐의 길이가 1 증가하고, 인덱스 0에서 가장 최근 작업의 `task_id`와 `prompt`를 확인할 수 있다. 이는 현재 코드에서 예상되는 동작이며, 실제 컨테이너에서 확인할 복습 항목이다.

실습 종료:

```powershell
docker compose down
```