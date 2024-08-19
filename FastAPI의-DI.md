FastAPI에서 Dependency Injection(DI)은 주로 함수 인수와 `Depends`라는 유틸리티를 사용하여 지원됩니다. 
이 방식은 FastAPI의 핵심 기능 중 하나로, 의존성을 선언적이고 간결하게 주입할 수 있게 해줍니다.

### 기본 사용 방법

1. **의존성 함수 정의**:
   - 먼저, 주입하고자 하는 의존성을 제공하는 함수를 정의합니다. 이 함수는 보통 필요한 리소스를 초기화하거나 데이터를 가져오는 등의 작업을 합니다.
   - 이 함수는 `async` 또는 일반 함수로 정의할 수 있으며, `return` 문을 사용하여 해당 의존성을 반환합니다.

   ```python
   from fastapi import Depends, FastAPI

   app = FastAPI()

   def get_database():
       db = {"db_connection": "connected"}
       return db
   ```

2. **의존성 주입**:
   - 의존성을 필요로 하는 경로 함수에서 `Depends`를 사용해 의존성을 주입받습니다.
   - `Depends`는 의존성 함수를 호출하고, 그 결과를 해당 경로 함수의 인수로 전달합니다.

   ```python
   @app.get("/items/")
   async def read_items(db = Depends(get_database)):
       return {"db_status": db["db_connection"]}
   ```

   - 이 코드에서 `get_database` 함수가 `db` 인수에 주입되고, 경로 함수는 이 인수를 사용하여 작업을 수행합니다.

3. **의존성 계층**:
   - 의존성은 계층 구조로 정의할 수도 있습니다. 즉, 한 의존성 함수가 다른 의존성을 주입받을 수 있습니다.

   ```python
   def get_settings():
       return {"setting_value": "value"}

   def get_database(settings = Depends(get_settings)):
       db = {"db_connection": f"connected with {settings['setting_value']}"}
       return db

   @app.get("/items/")
   async def read_items(db = Depends(get_database)):
       return {"db_status": db["db_connection"]}
   ```

4. **의존성 클래스 사용**:
   - FastAPI에서는 클래스도 의존성으로 사용할 수 있습니다. 클래스의 인스턴스를 의존성으로 주입할 수 있으며, 의존성 주입 시 클래스의 `__init__` 메소드가 호출됩니다.

   ```python
   class Database:
       def __init__(self, url: str):
           self.url = url
           self.connection = f"connected to {self.url}"

   def get_database():
       return Database("sqlite:///:memory:")

   @app.get("/items/")
   async def read_items(db: Database = Depends(get_database)):
       return {"db_status": db.connection}
   ```

### DI의 주요 장점

- **테스트 용이성**: 의존성 함수를 모킹(mocking)하거나 대체하여 테스트를 쉽게 수행할 수 있습니다.
- **유연성**: 코드의 다양한 부분에서 동일한 의존성을 재사용할 수 있습니다.
- **코드 모듈화**: 의존성을 별도의 함수로 분리함으로써 코드의 모듈성과 유지 보수성을 향상시킵니다.

## 주의 사항
- 엔드포인트 함수가 아닌 일반 함수에서 사용할 때, 해당 함수가 엔드포인트 함수에 대해 의존성 함수로 제공되는 것이 아닌 다른 곳에서 호출되어 사용된다면 정상 작동하지 않음 

### 잘못된 예시
```python
from fastapi import Depends, FastAPI

class MyService:
    # 2. 클래스 생성자에서 작동하지 않음 
    def __init__(self, db = Depends(get_database)):
        self.db = db

    def get_data(self):
        return self.db.get_data()

def get_database():
    return {"db_connection": "connected", "get_data": lambda: "data"}

app = FastAPI()

# 1. MyService의 생성자를 의존성함수로 호출
@app.get("/items/")
async def read_items(service: MyService = Depends(MyService)):
    return {"data": service.get_data()}

```


### 올바른 예시
```python
from fastapi import Depends, FastAPI

class MyService:
    def __init__(self, db):
        self.db = db

    def get_data(self):
        return self.db["get_data"]()

def get_database():
    return {"db_connection": "connected", "get_data": lambda: "data"}

app = FastAPI()

# 2. MyService 인스턴스를 생성할 때 get_database 의존성을 주입
def my_service_factory(db = Depends(get_database)):
    return MyService(db)

@app.get("/items/")
# 1. 의존성 함수 호출
async def read_items(service: MyService = Depends(my_service_factory)):
    return {"data": service.get_data()}

```