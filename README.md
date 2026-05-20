# 🚀 [프로젝트명] - 취업 성공을 위한 포트폴리오 리드미 template

> **자바 스프링 부트(Java Spring Boot) 백엔드 개발자 포트폴리오의 표준 양식입니다.**  
> 기술 면접관과 인사 담당자에게 **"단순히 기능을 구현한 것을 넘어, 기술의 원리를 이해하고 문제를 주도적으로 해결하는 개발자"**라는 인상을 줄 수 있도록 설계되었습니다. 포트폴리오 프로젝트에 맞게 아래 내용을 커스텀하여 채워보세요!

---

## 📌 목차 (Table of Contents)
1. [프로젝트 개요 및 핵심 아키텍처](#1-프로젝트-개요-및-핵심-아키텍처-project-overview--architecture)
2. [기술 스택 및 선정 이유 (Tech Stack & Rationale)](#2-기술-스택-및-선정-이유-tech-stack--rationale)
3. [핵심 기능 및 비즈니스 흐름도 (Core Features & Flow)](#3-핵심-기능-및-비즈니스-흐름도-core-features--flow)
4. [ERD 및 데이터베이스 설계 (ERD & Database Design)](#4-erd-및-데이터베이스-설계-erd--database-design)
5. [트러블슈팅 및 성능 개선 경험 (Troubleshooting & Optimization)](#5-트러블슈팅-및-성능-개선-경험-troubleshooting--optimization-🔥-가장-중요)
6. [인프라 구조 및 CI/CD 파이프라인 (Infrastructure & CI/CD)](#6-인프라-구조-및-cicd-파이프라인-infrastructure--cicd)

---

## 1. 프로젝트 개요 및 핵심 아키텍처 (Project Overview & Architecture)

### 💡 서비스 한 줄 소개
* *예시: "대용량 트래픽 상황에서도 안정적으로 작동하는 실시간 한정판 선착순 쿠폰 발급 시스템"*

### 🎯 기획 배경 및 해결하고자 한 문제
* **기존의 문제**: 선착순 이벤트 시 대량의 동시 요청으로 인한 데이터베이스 병목 및 서버 다운 발생.
* **프로젝트의 목적**: Redis 및 비동기 큐를 활용한 데이터베이스 부하 분산 및 분산 락(Distributed Lock)을 통한 동시성 제어 해결.

### 🏗️ 시스템 아키텍처 (System Architecture)
> 면접관이 전체 구조를 한눈에 파악할 수 있도록 전체 데이터 흐름과 컴포넌트 구조를 Mermaid 다이어그램으로 시각화합니다.

```mermaid
graph TD
    Client([클라이언트/웹 브라우저]) -->|HTTPS 요청| Nginx[Nginx Reverse Proxy]
    Nginx -->|로드 밸런싱| APIServer1[Spring Boot App - WAS 1]
    Nginx -->|로드 밸런싱| APIServer2[Spring Boot App - WAS 2]
    
    APIServer1 & APIServer2 -->|세션 클러스터링 / 분산 락| Redis[(Redis Cash & Lock)]
    APIServer1 & APIServer2 -->|쓰기 작업 비동기 처리| Kafka{Apache Kafka}
    
    Kafka -->|이벤트 소비 및 DB 적재| Consumer[Spring Boot Consumer]
    Consumer -->|JPA / Bulk Insert| MySQL[(MySQL RDB - Primary)]
    MySQL -->|Replication| MySQLReplica[(MySQL RDB - Replica)]
```

---

## 2. 기술 스택 및 선정 이유 (Tech Stack & Rationale)

> 단순히 "공부하기 위해 썼다"가 아닌, **"서비스 요구사항 해결을 위한 최선의 선택"**이었음을 논리적으로 기술합니다.

| 기술 분류 | 기술 도구 | 선정 이유 및 적용 포인트 |
| :--- | :--- | :--- |
| **Backend** | **Java 17 / Spring Boot 3.x** | - Records, Pattern Matching 등 자바 최신 문법을 활용한 가독성 높은 코드 작성<br>- Spring Boot의 내장 톰캣 및 다양한 스타터를 통한 생산성 향상 |
| **Database** | **MySQL 8.0** | - 관계형 데이터의 일관성 및 트랜잭션 보장 (ACID)<br>- Read/Write 복제(Replication) 구성을 통한 쿼리 성능 분산 최적화 |
| **ORM** | **Spring Data JPA & QueryDSL** | - 컴파일 시점에 쿼리 오류를 잡을 수 있는 안정적인 타입-세이프(Type-safe) 동적 쿼리 작성<br>- 반복적인 CRUD의 자동화 및 N+1 문제 해결을 위한 Fetch Join 적용 |
| **Cache & Lock** | **Redis** | - 메모리 기반의 빠른 읽기/쓰기를 활용한 토큰 기반 세션 관리 및 인기 데이터 캐싱<br>- Redisson 라이브러리를 활용한 동시성 제어용 분산 락(Distributed Lock) 구현 |
| **DevOps** | **Docker, GitHub Actions, AWS** | - AWS EC2 인프라 및 RDS, ElastiCache 인스턴스를 통한 상용 수준 환경 구축<br>- GitHub Actions 및 Docker를 활용하여 빌드 및 배포 자동화(CI/CD) 구현 |

---

## 3. 핵심 기능 및 비즈니스 흐름도 (Core Features & Flow)

> 구현한 기능 중 **기술적 도전 과제**가 있었던 핵심 기능 2~3가지를 선정하여 흐름을 시각화합니다.
> *(예시: 동시성 이슈를 극복해야 하는 쿠폰 발급 흐름)*

### 🎫 핵심 기능: 동시성 보장 선착순 쿠폰 발급 흐름

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant API as Spring Boot WAS
    participant Redis as Redis (Redisson)
    participant DB as MySQL DB

    User->>API: 쿠폰 발급 요청 (POST /api/v1/coupons/issue)
    rect rgb(240, 248, 255)
        Note over API, Redis: 동시성 제어를 위한 분산 락 획득 시도
        API->>Redis: Lock 획득 요청 (Lock Key: coupon_id)
        alt 락 획득 성공
            Redis-->>API: Lock 획득 성공 완료
            API->>Redis: 현재 남은 쿠폰 수량 조회 (Redis Decr 이용)
            Redis-->>API: 남은 잔여 수량 반환
            alt 수량 존재함
                API->>DB: 쿠폰 발급 이력 저장 (Transaction 시작)
                DB-->>API: 저장 완료 (Commit)
                API->>Redis: Lock 해제
                API-->>User: 200 OK (발급 성공)
            else 잔여 수량 부족
                API->>Redis: Lock 해제
                API-->>User: 400 Bad Request (품절)
            end
        alt 락 획득 실패 (대기 시간 초과)
            Redis-->>API: Lock 획득 실패
            API-->>User: 429 Too Many Requests (잠시 후 다시 시도)
        end
    end
```

---

## 4. ERD 및 데이터베이스 설계 (ERD & Database Design)

> 정규화 및 인덱스 설계 고민, 조인 최적화를 고려한 테이블 구조를 제시합니다.

```mermaid
erDiagram
    MEMBER {
        Long id PK "Auto Increment"
        String email UK "로그인 이메일"
        String password "암호화 비밀번호"
        String name "사용자 이름"
        datetime created_at "생성일자"
    }
    
    COUPON {
        Long id PK "Auto Increment"
        String title "쿠폰명"
        int total_quantity "총 발급 수량"
        int issued_quantity "현재 발급된 수량"
        datetime end_date "만료일시"
    }

    MEMBER_COUPON {
        Long id PK "Auto Increment"
        Long member_id FK "MEMBER.id"
        Long coupon_id FK "COUPON.id"
        datetime used_at "사용일시 (NULL 가능)"
        datetime created_at "발급일시"
    }

    MEMBER ||--o{ MEMBER_COUPON : "owns"
    COUPON ||--o{ MEMBER_COUPON : "issued_to"
```

* **인덱스 설계 전략**: 
  - `MEMBER_COUPON` 테이블의 `member_id`와 `coupon_id` 복합 인덱스(Composite Index) 설정을 통해, 특정 사용자가 특정 쿠폰을 중복 발급했는지 확인하는 쿼리의 조회 속도를 기존 대비 10배 개선했습니다.

---

## 5. 트러블슈팅 및 성능 개선 경험 (Troubleshooting & Optimization) 💥 (가장 중요)

> **이 섹션은 포트폴리오의 합격 여부를 결정하는 핵심 영역입니다.** 
> 단순히 버그를 고친 수준을 넘어 성능 문제를 분석하고, 대안을 찾아 수치적으로 개선한 경험을 작성해야 합니다.

### 🚨 [문제 상황] 1,000명의 동시 사용자가 쿠폰을 발급받을 때 Race Condition 발생 및 오버발급 이슈
* **상황**: nGrinder를 이용해 1,000명의 가상 사용자가 동시에 단 100장만 발행 가능한 쿠폰 요청을 보낼 때, 쿠폰이 100장이 아닌 150장 이상 초과 발급되는 치명적인 데이터 부정확성 문제 발생.

### 🔍 [원인 분석]
1. 여러 트랜잭션이 동시에 데이터베이스의 `issued_quantity` 값을 읽어(Select) 간격 차이로 인해 아직 증가하지 않은 기존 값을 기준으로 갱신(Update) 처리함.
2. 흔히 말하는 **Lost Update(갱신 분실)** 및 **Race Condition**이 서비스단에서 발생.

### 🛠️ [해결 전략 및 검토안]
* **대안 1**: 데이터베이스 레벨의 **Pessimistic Lock (비관적 락)** 적용
  - *장점*: 확실한 정합성 보장.
  - *단점*: 커넥션 점유 대기 시간이 길어져 처리량(Throughput)이 급격히 저하됨.
* **대안 2**: Redis 기반의 **분산 락 (Distributed Lock - Redisson)** 도입
  - *장점*: 데이터베이스에 락 부하를 주지 않고, 고속의 In-Memory 기반 스핀락 부하 없이 pub/sub 방식으로 락을 제어할 수 있어 효율적임.
  - *선택*: **대안 2**를 채택하여 DB 트랜잭션 진입 전 Redis에서 요청을 제어하기로 결정.

### 📈 [개선 결과 및 수치 분석]
* **데이터 정합성**: 1,000회 동시 요청 테스트 결과, 100장의 쿠폰만 정확히 발급 완료 (**오류율 0% 달성**).
* **처리 성능(TPS)**: 성능 저하를 방지하기 위해 DB 락 대신 분산 락과 Redis 원자적 연산(`DECR`)을 도입하여, 동시 요청 처리량을 **기존 비관적 락 대비 약 220% 향상(250 TPS -> 800 TPS)**시켰습니다.

---

## 6. 인프라 구조 및 CI/CD 파이프라인 (Infrastructure & CI/CD)

> 빌드, 테스트, 배포가 자동화되어 배포의 안정성이 확보되었음을 입증합니다.

```mermaid
flowchart LR
    Developer[개발자] -->|Git Push| GitHub[GitHub Repository]
    GitHub -->|Webhook 트리거| G_Actions[GitHub Actions]
    
    subgraph CI Pipeline
        G_Actions -->|Gradle Build| Build[프로젝트 빌드 및 테스트 수행]
        Build -->|Dockerize| Docker[Docker 이미지 빌드]
        Docker -->|Docker Push| Hub[Docker Hub/AWS ECR]
    end
    
    subgraph CD Pipeline
        Hub -->|Deploy SSH Signal| TargetServer[AWS EC2 Target Instance]
        TargetServer -->|Pull & Run| Container[Docker-compose Up - Green]
        TargetServer -->|Health Check Success| NginxSwitch[Nginx Port Routing Switch]
    end
```

### ⚙️ CI/CD 상세 설정 내용
* **무중단 배포(Zero-Downtime Deployment)**: Nginx의 리버스 프록시 설정을 이용하여 **Blue-Green 방식**의 무중단 배포를 실현하였습니다. 새로운 배포 버전 가동 시 포트 라우팅을 자동으로 교체하여 사용자 서비스 중단을 차단하였습니다.
* **보안성 확보**: 데이터베이스 비밀번호, Redis 커넥션 정보 등 민감 정보들은 `GitHub Secrets` 및 `Dotenv` 환경변수로 주입하여 소스코드 유출을 원천적으로 차단했습니다.

---

### 👨‍💻 프로젝트 참여자 및 담당 역할
- **홍길동 (백엔드 개발자)**
  - 쿠폰 발급 도메인 설계, Redis 분산 락을 통한 동시성 제어 로직 구현.
  - AWS EC2, Nginx, Docker를 활용한 CI/CD 배포 파이프라인 구축 및 무중단 배포 적용.
  - nGrinder를 활용한 스트레스 테스트 및 쿼리 튜닝 성능 개선 주도.
