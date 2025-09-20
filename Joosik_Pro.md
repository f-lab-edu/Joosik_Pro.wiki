## 📈 Joosik_Pro: 경제 커뮤니티 백엔드 서버

**Joosik_Pro**는 REST API 기반의 경제 커뮤니티 백엔드 서버 프로젝트입니다. 단순한 기능 구현을 넘어 아래의 목표를 가지고 개발을 진행했습니다.

* **대규모 트래픽 처리:** 성능 최적화를 통해 많은 사용자의 요청을 안정적으로 처리합니다.
* **분산 환경 안정성:** 다중 서버 환경에서 발생할 수 있는 동시성 문제를 해결합니다.
* **지속 가능한 코드:** 유지보수가 용이한 클린 코드 아키텍처를 설계합니다.

핵심 기능은 성능 및 동시성 테스트를 거쳤으며 단순 CRUD 작업에서 마무리 되지 않도록 노력했습니다. 

---

###  주요 기능 (Core Features)

*  **게시글/커뮤니티:** 게시글 CRUD, 대댓글, 팔로우/언팔로우 기능
*  **실시간 랭킹:** 게시글 조회수 기반 실시간 순위 제공
*  **주식 정보:** 실시간 주식 시세 정보 제공
*  **선착순 이벤트:** 대규모 트래픽을 가정한 동시성 제어 이벤트

---

###  기술 스택 (Tech Stack)

* **Backend:** `Java 17`, `Spring Boot`, `Spring Data JPA`, `Spring Batch`
* **Data Store & Messaging:** `MySQL`, `Redis`, `Kafka`
* **DevOps & CI/CD:** `AWS EC2`, `Jenkins`, `Docker`
* **Monitoring & Testing:** `Prometheus`, `Grafana`, `Pinpoint`, `nGrinder`, `JUnit5`

---

### 📅 개발 기간 (Development Period)

* **1단계 (25.03 ~ 25.09):** 핵심 기능 구현 및 기반 기술 학습
* **2단계 (계획 중):** 서비스 고도화 및 실제 출시 준비