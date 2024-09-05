
#### 1. 학습 계획
- 주제 : Redis
- 목표 : 게시글 좋아요 데이터를 캐싱하여 실시간 인기 게시글 기능 구현
- 학습 방법
  - 영상
    - [파이썬 클라이언트 사용법](https://www.youtube.com/watch?v=-KWSbCXIRRQ&t=2s)
  - 문서
    - [공식문서 redis with fastapi](https://redis.io/learn/develop/python/fastapi)
    - [Redis-py](https://redis.readthedocs.io/en/stable/examples.html)

#### 2. 실천 전략
- 평일 21:00 - 22:00
- 주말 09:00 - 10:00, 22:00 - 23:00

#### 3. 실습 계획
- 실습 1
  - [x] ~~Redis 기본 개념 학습 (캐싱, 데이터 구조 등)~~
  - [x] ~~Redis 설치 및 로컬 환경에서 Redis 서버 실행하기~~

- 실습 2
  - [ ] Python redis-py 라이브러리 설치 및 기본 연결 설정
  - [ ] redis-py를 사용해 기본 명령어 연습 (SET, GET, INCR, DEL 등)
  - [ ] 간단한 Python 스크립트를 작성하여 Redis에 데이터 저장 및 조회하기

- 실습 3
  - [ ] Redis에서 EXPIRE 명령어를 사용하여 데이터의 TTL(Time-to-Live) 설정하기
  - [ ] 사용자 세션 데이터를 Redis에 저장하고, 일정 시간이 지나면 세션이 자동으로 만료되도록 설정
  - [ ] Python 코드에서 TTL을 적용하여 사용자 세션 관리 기능 구현

- 실습 4
  - [ ] Redis의 ZSET(정렬된 집합)을 사용하여 사용자 점수를 기준으로 순위 정렬하기  
  - [ ] Python 코드에서 Redis ZADD, ZRANGE 명령어를 사용해 상위 N명의 사용자 점수를 조회하는 리더보드 기능 구현
  - [ ] 사용자 ID와 점수를 Redis ZSET에 저장하고, 상위 N명의 점수를 조회

- 실습 5
  - [ ] Redis와 데이터베이스 간의 데이터 동기화 필요성 이해
  - [ ] Redis의 WATCH와 MULTI/EXEC 명령어를 사용하여 트랜잭션 구현
  - [ ] Redis를 캐시로 사용할 때 발생할 수 있는 Cache-Aside, Write-Through, Write-Behind 패턴에 대한 이해

#### 4. 실습 회고
- 실습에서 실패한 원인 분석

#### 6. 보완
- 실패한 내용은 보완하여 작업
- 성공한 내용은 개선, 복습위한 계획 수

#### 7. 목표 작업 수행
- 목표 작업: 실시간 인기 게시글 구현
- 내용:
  - Redis의 ZSET을 사용하여 게시글의 "좋아요" 수를 기준으로 순위를 정렬하고 저장
  - 실시간으로 상위 N개의 인기 게시글을 조회하는 Python 코드 구현
  - 다양한 시나리오(예: 특정 게시글의 "좋아요" 수가 급격히 증가하는 경우)를 테스트하여 실시간 기능이 정상적으로 동작하는지 확인
  - Redis의 성능 최적화 기법(파이프라이닝, 연결 풀 등)을 적용하여 실시간 조회 성능을 최적화

#### 8. 최종 회고
- 해당 학습 내용에 대한 회고 작성
  - 필요성, 난이도, 비슷한 스킬, 기존 목표 달성 여부

---
## 1일차 2024.09.04 21:00-22:00
- 학습계획 수립완료

## 2일차 2024.09.04 20:30-22:00
### Redis 기본 개념 학습 
- 캐싱
  - 원본 보다 빠른 접근(인메모리 저장소)
  - 반복 접근
- 데이터 구조
  - k-v
- lazyloading
  - 캐시를 먼저 히트 후 없으면 데이터를가져와 사용 후 캐싱
- 명령어
  - INCR : 값을 증가 시킴
  - INCRBY : 값을 원하는 만큼 증가 시킴
- 아키텍쳐 구조
![image](https://github.com/user-attachments/assets/3d746825-a963-43e9-9fc5-b7e122696347)

추후에 캐시 사용량이 많아지면 아키텍쳐를 검토하여 고가용성을 확보해야할 수 있음

### Redis 설치 및 로컬 환경에서 Redis 서버 실행하기
- [Repo](https://github.com/RunningLearner/Redis_UL.git)
