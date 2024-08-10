### 1주차 (DB & Docker)

Q. NoSQL DB와 SQL DB의 차이점은? 각각 어느 상황에서 사용할 수 있을까? 그래프 종류별(그래프, key-value, 관계형 등)로 예시를 들어 설명해보아라.

<br>

Q. N+1 문제란 무엇이고, JPA에서 이를 예방할 수 있는 방법은?

<br>

Q. Docker와 VM의 차이점은? Docker가 항상 VM보다 우세하다고 할 수 있을까?

<br>

Q. Docker에서 이미지 레이어를 효율적으로 관리하는 방법은 무엇인가? Docker 이미지 레이어의 개념을 설명하고, Dockerfile 작성 시 이미지 레이어 최적화를 위한 베스트 프랙티스를 설명하시오.

<br>

Q. Docker가 namespace과 cgroup을 사용하는 목적은 무엇인가?

<hr>

### 2주차 (Reactive Programming)

Q. Flux와 Mono의 차이에 대해서 설명해보아라.

<br>

Q. 블로킹 vs 논블로킹과 동기 vs 비동기의 차이에 대해서 설명해보아라. 비동기 프로그래밍에서 발생할 수 있는 문제점은 무엇이 있을까?

<br>

Q. Reactor에서 제공하는 Backpressure가 무엇인가?

<br>

Q. Reactor에서 제공하는 sinks()에 대해서 설명해보아라.

<br>

Q. 리액티브 프로그래밍에서 발생할 수 있는 "콜드"와 "핫" Sequence의 차이를 설명해보아라.

<br>

Q. Websocket과 SSE의 차이에 대해서 설명해보아라.

<hr>

### 3주차 (Proxy, Serverless, LoadBalancing, Protocol)

Q. 리버스 프록시와 포워드 프록시 차이는 무엇인가?

<br>

Q. WS와 WAS의 차이는 무엇인가?

<br>

Q. Serverless가 무엇이고 어디에 활용할 수 있겠는가?

<br>

Q. 로드밸런싱이 무엇이고, 이를 구현할 수 있는 알고리즘에는 무엇이 있는가?

<br>

Q. Stateful과 Stateless의 차이는 무엇인가? 각각에 해당하는 프로토콜에는 무엇이 있을까?

<br>

Q. TCP와 HTTP가 통신이 이루어지는 관계에 대해서 자세히 설명해보아라.

<hr>

### 4주차 (API Rate Limiter, API Gateway, Caching, Redis, Race Condition)

Q. API Rate Limiter를 구현할 수 있는 알고리즘 4가지를 설명해보아라.

<br>

Q. API Gateway의 필요성에 대해서 설명해보아라.

<br>

Q. 캐싱의 읽기 전략과 쓰기 전략들에 대해서 각각 설명해보아라. 어떤 조합을 이용하는 것이 제일 좋을까?

<br>

Q. 캐싱은 어떤 데이터에 대해서 해야 효과적인지 예시와 함께 서술하여라.

<br>

Q. 캐시의 TTL과 Cache Stampede 현상에 대해서 서술해보아라.

<br>

Q. Redis와 Memcached의 차이는 무엇인가?

<br>

Q. Redis의 데이터 구조(예: String, List, Set, Hash, Sorted Set)와 각 구조의 사용 사례를 설명하시오.

<br>

Q. 실시간 인기 검색어 기능을 구현하려고 한다. 어떻게 구현하면 좋을지 이야기해보시오.

<br>

Q. 동시성을 예방할 수 있는 방안을 아는만큼 서술해보아라.

<br>

Q. Java의 Synchronized 매서드 자체를 Transaction을 걸더라도 동시성은 예방되지 않는다. 이유가 무엇인가? 또한, Transaction 시작 전에 synchronized를 묶어버어도 해결되지 않는다. 그 이유가 무엇인가?

<br>

Q. Named Lock 같은 경우는 스케일 아웃 하더라도 성능이 늘어나지 않는다. 반면에 Redis 분산락은 스케일 아웃하면 성능이 좋아진다. 이유가 무엇인가? Multiplexing I/O의 epoll 매커니즘과 연관지어 설명해보아라.

<br>

Q. Spring의 Lettuce와 Redission 두 Redis Client 라이브러리의 차이는 무엇인가? Lock의 관점에서 설명해보아라.

<hr>

### 5주차 (Security)

Q. TLS와 mTLS의 차이에 대해서 이야기 해보아라.

<br>

Q. HTTP와 HTTPS의 차이를 설명하고, HTTPS의 작동 과정에 대해서 서술해 보아라.

<br>

Q. 세션과 쿠키의 차이에 대해서 설명해보아라.

<br>

Q. CSRF에 대해서 설명해보아라.

<br>

Q. JWT와 OAuth의 차이는 무엇이 있을까?

<br>

Q. JWT의 구조와 보안상의 고려사항은 무엇인가?

<br>

Q. 단방향 암호화에 대해서 설명해보아라.

<br>

Q. OWASP Top 10이란 무엇이며, 주요 취약점은 무엇인가?

<br>

Q. CORS란 무엇이며, preflight request란 무엇인지 설명해보아라.

<br>

Q. 비밀번호 암호화에 대해서 설명해보아라.

<br>

Q. 서버에서 비밀 키를 어떻게 안전하게 보관할 것인지 이야기해보아라.

<br>

Q. SQL 인젝션 공격이란 무엇이며, 이를 방지하기 위한 방법은 무엇인가?

<br>

Q. 백엔드 서비스에서 사용자 입력을 검증하는 중요성은 무엇이며, 이를 구현하는 방법은 무엇인가?

<hr>

### 6주차 (System Design - #1)

Q. SNS에서 친구 관계에 대해 기록을 하고 싶다. 어떤 종류의 DB를 사용하는 것이 적절할까? 그 이유는?

<br>

Q. 사용자의 위치 정보를 기반으로 근처의 상점을 추천하는 기능을 구현하려고 한다. 어떤 데이터베이스를 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 실시간 인기 급상승 검색어를 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 사용자 인증을 위한 시스템을 구현하려고 한다. 이때, 다중 기기 접속을 막고, 로그인 중인 사용자를 강퇴시킬 수 있어야 한다. 어떤 인증 방식을 활용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 대규모 로그 데이터를 실시간으로 분석하고 싶다. 어떤 기술 스택을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 실시간으로 가격 변동을 반영하는 쇼핑몰을 구축하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 채팅 애플리케이션에서 실시간 메시징 기능을 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. API Rate Limiter를 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 이미지 리사이징 기능을 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 이메일 알림 기능을 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 유튜브나 구글 드라이브와 같이 대규모 파일을 효율적으로 처리하고 저장하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 웹 애플리케이션의 정적 콘텐츠를 지역별로 보다 빠르게 제공하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<hr>

### 7주차 (Message Broker, Kafka)

Q. Kafka idempotence(멱등성) 보장 원리가 어떤건가요
A.

<br>
Q. 리플리케이션 동작 원리에 대해서 설명해주세요
A.

<br>
Q. 리플리케이션은 시간이 오래걸리는 작업이 아닌가요
A.

<br>
Q. 파티셔너에 대해서 설명해주세요
A.

<br>
Q. 리더에 포크에 대해서 설명해주세요
A.

<br>
Q. 컨트롤러에 대해서 설명해주세요
A.

<br>
Q. 로그 세그먼트에 대해서 설명해주세요
A.

<br>
Q. 파티셔너에 대해서 설명해주세요
A.

<br>
Q. 중복없는 전송에 대해서 설명해주세요
A.

<br>
Q. 정확히 한 번 전송하는 로직에 대해서 설명해주세요
A.

<br>
Q. 컨슈머 리밸런싱에 대해서 설명해주세요
A.

<br>
Q. 주키퍼가 무엇인가요
A.

<hr>

### 8주차 (API Communication Protocols, Network Protocols)

Q. REST와 GRPC의 차이점은 무엇인가?

A.

<br>
Q. GraphQL과 REST의 차이점은 무엇인가?

A.

<br>
Q. MQTT란 무엇이며, 어떤 상황에서 사용되는가?

A.

<br>
Q. RESTful API의 장점과 단점은 무엇인가?

A.

<br>
Q. GRPC에서 프로토콜 버퍼를 사용하는 이유는 무엇인가?

A.

<br>

Q. GraphQL의 주요 특징과 장점은 무엇인가?

A.

<br>
Q. REST API 설계 시 고려해야 할 사항은 무엇인가?

A.

<br>
Q. GRPC의 양방향 스트리밍이란 무엇인가?

A.

<br>
Q. MQTT 프로토콜의 QoS 레벨에 대해 설명하시오.

A.

<br>
Q. REST와 SOAP의 차이점은 무엇인가?

A.

<br>
Q. GraphQL의 단점과 한계는 무엇인가?

A.

<br>
Q. RESTful API와 JSON
의 차이점은 무엇인가?

A.

<br>
Q. GRPC의 주요 장점은 무엇인가?

A.

<br>
Q. GraphQL 스키마 정의 언어(SDL)란 무엇인가?

A.

<br>
Q. MQTT 브로커와 클라이언트의 역할은 무엇인가?

A.

<br>
Q. REST API의 버전 관리는 어떻게 이루어지는가?

A.

<br>
Q. GRPC의 서비스 정의 파일에서 주요 요소는 무엇인가?

A.

<br>
Q. GraphQL의 서브스크립션은 무엇인가?

A.

<br>
Q. MQTT의 유지 알라이브(Keep Alive) 메시지는 무엇을 의미하는가?

A.

<hr>

### 9주차 (Java, Spring)

<hr>

### 10주차 (Cloud)

Q. AWS Lambda에는 한계가 많다. 예를 들어, 메모리의 한계, 동시성의 한계, RDB와 Connection Pool 문제, Cold Start 문제 등등... 어떻게 극복할 수 있을까? 

<hr>

### 11주차 (Development)

Q. Agile이 무엇인가?

Q. TDD가 무엇인가?

<hr>

### 12주차 (System Design - #2)

Q. 화상 채팅 기능을 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

Q. 자동 검색어 완성 기능을 구현하려고 한다. 어떤 기술을 사용할 것이며, 어떻게 구현할 것인가?

<br>

<hr>

### 13주차 (CI/CD, Devops)

Q. SRE와 Devops의 차이가 무엇인가?

Q. 무중단 배포 방식들에 대해서 설명해보아라.

### 14주차 (DB Transaction)

Q. 분산 트랜잭션

Q. 이기종 트랜잭션

Q. Trnasaction outbox 패턴이야기
