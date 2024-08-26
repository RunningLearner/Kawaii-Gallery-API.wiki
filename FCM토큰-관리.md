# 시퀀스 다이어그램
```mermaid
sequenceDiagram
    participant FlutterApp as Flutter App
    participant FastAPIServer as FastAPI Server
    participant Database as Database
    participant FirebaseFCM as Firebase FCM

    FlutterApp->>FirebaseFCM: 1. FCM Token 요청
    FirebaseFCM-->>FlutterApp: FCM Token 발급
    
    FlutterApp->>FastAPIServer: 2. 서버에 Token 전송
    FastAPIServer->>Database: 3. Token 저장
    
    Liking User->>FastAPIServer: 4. 게시글에 좋아요 클릭
    FastAPIServer->>Database: 5. 해당 게시글 사용자의 FCM Token 쿼리
    
    Database-->>FastAPIServer: FCM Token 반환
    FastAPIServer->>FirebaseFCM: 6. FCM 알림 요청
    FirebaseFCM-->>FlutterApp: 7. 알림 전송
    
    FlutterApp-->>Author User: 8. 알림 표시


```

# Q. 사용자컬렉션에서 관리할까? 아니면 토큰 컬렉션을 따로 관리해야할까?

사용자의 FCM 토큰을 관리하는 방법 

1. **사용자 문서 내에 토큰을 포함하는 방법**
2. **별도의 토큰 컬렉션을 만드는 방법**

### 1. 사용자 문서 내에 토큰을 포함하는 방법

이 방법은 사용자의 데이터를 한 곳에 모아두는 것이 장점입니다. 사용자의 문서에 FCM 토큰을 배열 형태로 포함시킵니다. 이 방법은 사용자별로 관리하기가 용이하며, 사용자의 모든 토큰을 한 곳에서 쉽게 관리할 수 있습니다.

#### 예시:

```json
{
  "_id": "user1",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "fcm_tokens": [
    {
      "token": "token1_abc123",
      "device": "Android",
      "created_at": "2023-01-01T12:00:00Z"
    },
    {
      "token": "token2_def456",
      "device": "iOS",
      "created_at": "2023-01-02T14:00:00Z"
    }
  ]
}
```

### 장점:
- 사용자와 관련된 데이터를 한 곳에서 관리할 수 있습니다.
- MongoDB의 문서가 크지 않다면 관리가 쉽습니다.

### 단점:
- 사용자의 토큰이 많아지면 문서의 크기가 커질 수 있습니다.
- 특정 토큰을 검색하거나 관리할 때 비효율적일 수 있습니다.

### 2. 별도의 토큰 컬렉션을 만드는 방법

이 방법은 사용자의 FCM 토큰을 별도의 컬렉션에서 관리합니다. 이 접근 방식은 특히 다수의 기기를 사용하는 사용자나 토큰이 자주 변경되는 경우에 유리합니다.

#### 예시:

`users` 컬렉션:
```json
{
  "_id": "user1",
  "name": "John Doe",
  "email": "john.doe@example.com"
}
```

`tokens` 컬렉션:
```json
{
  "_id": "token1_abc123",
  "user_id": "user1",
  "device": "Android",
  "created_at": "2023-01-01T12:00:00Z"
},
{
  "_id": "token2_def456",
  "user_id": "user1",
  "device": "iOS",
  "created_at": "2023-01-02T14:00:00Z"
}
```

### 장점:
- 토큰 관리를 독립적으로 수행할 수 있어 데이터베이스 구조가 유연합니다.
- 특정 토큰을 검색하거나 삭제하는 작업이 더 용이합니다.
- 많은 사용자가 여러 기기를 사용하는 경우, 데이터를 분리하여 성능을 최적화할 수 있습니다.

### 단점:
- 사용자와 토큰 간의 관계를 유지하기 위해 조인이 필요할 수 있습니다.
- 데이터 구조가 조금 더 복잡해질 수 있습니다.


### 결론
쿼리 효율성 비교
1. 사용자 정보에서 tokens 필드만 가져오는 방법
user_id 정보로 사용자 정보 조회 후 tokens만 가져오기
2. 토큰 컬렉션에서 이메일로 토큰을 가져오는 방법
user_id 정보로 token 컬렉션에서 가져오기

=> 쿼리 최소화를 위해 토큰 컬렉션을 따로 관리하자 왜냐하면 푸시 알림을 보내는데 토큰만 있으면 되니까.