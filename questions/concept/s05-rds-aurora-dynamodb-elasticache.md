# #5회차 개념확인문제: RDS·Aurora·DynamoDB·ElastiCache

## 시작 복습 (#4 약점 3패턴)

**R05-01.** 클러스터 앱의 EC2 2대가 io2 EBS 볼륨 하나를 동시에 써야 하는데, 고가용성을 위해 두 EC2를 서로 다른 AZ에 두고 싶다. 맞는 설명은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. io2 Multi-Attach를 켜면 서로 다른 AZ의 인스턴스에도 붙일 수 있다
- B. Multi-Attach는 같은 AZ 인스턴스끼리만 되므로, AZ를 넘어 공유해야 하면 EFS 같은 공유 파일 시스템을 검토한다
- C. gp3 볼륨이면 AZ에 관계없이 Multi-Attach가 된다
- D. EBS 스냅샷을 실시간으로 다른 AZ에 동기화하면 두 AZ에서 동시에 쓸 수 있다

<details><summary>정답</summary>

정답: B
해설: EBS·Multi-Attach는 그 AZ 안에서만(io1·io2). AZ 넘어 공유 = EFS. 스냅샷은 특정 시점 사진이라 실시간 동기화가 아니고, 다른 AZ로 '옮길' 때 새 볼륨을 만드는 용도. gp3는 Multi-Attach 불가.
</details>

**R05-02.** 온프레미스 서버가 iSCSI로 블록 스토리지를 마운트해 쓴다. 원본 데이터는 S3에 두고 자주 쓰는 데이터만 로컬에 남겨 온프레미스 스토리지 장비를 줄이고 싶다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. S3 File Gateway
- B. Tape Gateway
- C. FSx File Gateway
- D. Volume Gateway 캐시(Cached) 모드

<details><summary>정답</summary>

정답: D
해설: 프로토콜 먼저: iSCSI = Volume Gateway('S3'라는 단어에 끌려 File Gateway 고르지 않기). 원본 S3 + 로컬은 캐시만 = 캐시 모드. File Gateway는 NFS/SMB, Tape는 VTL.
</details>

**R05-03.** 데이터센터와 AWS 사이에 1Gbps Direct Connect가 있다. NAS 파일 30TB를 S3로 옮기고 전환일까지 매일 밤 바뀐 파일만 자동 동기화해야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. AWS DataSync 작업을 만들어 매일 스케줄로 실행한다
- B. Snowball Edge를 매일 주문해 바뀐 파일을 담아 보낸다
- C. Storage Gateway의 Tape Gateway로 매일 백업한다
- D. S3 Transfer Acceleration을 켜고 매일 수동으로 업로드한다

<details><summary>정답</summary>

정답: A
해설: 네트워크 + 스케줄 + 변경분만 = DataSync. Snowball은 배송 며칠이라 매일 불가, Transfer Acceleration은 원거리 업로드 가속일 뿐 자동·변경분 기능 없음.
</details>

## ① RDS: Multi-AZ vs 읽기 복제본

**C05-01.** RDS Multi-AZ(인스턴스 배포)의 대기(standby) 인스턴스에 대한 설명으로 옳은 것은? → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 대기 인스턴스로 읽기 트래픽을 나눠 보낼 수 있다
- B. 비동기 복제로 다른 리전에 만들어진다
- C. 동기 복제되며, 장애 시 같은 엔드포인트로 자동 장애 조치되고 평소엔 읽기를 받지 않는다
- D. 장애 조치가 일어나면 애플리케이션의 연결 문자열을 새 주소로 바꿔야 한다

<details><summary>정답</summary>

정답: C
해설: Multi-AZ = HA용 벤치 선수. 같은 리전 다른 AZ, 동기 복제, 자동 장애 조치, DNS 이름 그대로. 대기는 읽기 불가(읽기 분산은 읽기 복제본).
</details>

**C05-02.** RDS 읽기 복제본(Read Replica)에 대한 설명으로 옳은 것은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 비동기 복제되는 읽기 전용 인스턴스이며, 다른 리전에도 만들 수 있다
- B. 동기 복제되므로 원본과 데이터 차이가 전혀 없다
- C. 원본에 장애가 나면 자동으로 새 원본으로 승격된다
- D. 쓰기 쿼리도 받을 수 있어 쓰기 성능을 늘리는 데 쓴다

<details><summary>정답</summary>

정답: A
해설: 읽기 복제본 = 읽기 분산용, 비동기(복제 지연), AZ·리전 자유, RDS에선 수동 승격. 쓰기 불가.
</details>

**C05-03.** Lambda 함수 수천 개가 동시에 실행되며 RDS MySQL에 각자 연결을 열어 "too many connections" 오류가 난다. 가장 알맞은 해결책은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 읽기 복제본을 추가한다
- B. Multi-AZ를 켠다
- C. DB 인스턴스의 스토리지 용량을 늘린다
- D. Lambda와 DB 사이에 RDS Proxy를 둔다

<details><summary>정답</summary>

정답: D
해설: RDS Proxy = 연결 풀. DB 연결을 재사용해 연결 폭주를 막고 장애 조치 시간도 줄임. 복제본·Multi-AZ·스토리지는 연결 수와 무관.
</details>

## ② Aurora

**C05-04.** Aurora 클러스터 스토리지에 대한 설명으로 옳은 것은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 단일 AZ의 EBS 볼륨이며, 처음 만들 때 크기를 정해야 한다
- B. 3개 AZ에 6개 사본으로 저장되고, 용량이 자동으로 늘어난다
- C. 인스턴스(복제본)마다 데이터 전체를 별도 스토리지에 복사해 갖는다
- D. 데이터를 S3 Glacier에 저장하고 필요할 때 복원해 쓴다

<details><summary>정답</summary>

정답: B
해설: Aurora는 컴퓨팅과 공유 스토리지(클러스터 볼륨)가 분리. 3AZ×6사본, 자동 확장. 복제본은 같은 스토리지를 봐서 따로 복사하지 않음.
</details>

**C05-05.** Aurora 복제본 4대가 있다. 읽기 쿼리를 복제본들에 고르게 보내되, 복제본이 늘거나 줄어도 앱 설정을 바꾸지 않으려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 클러스터(Writer) 엔드포인트
- B. 각 복제본의 인스턴스 엔드포인트를 앱에서 돌아가며 호출
- C. Route 53 가중치 기반 레코드에 복제본 주소를 등록
- D. 리더(Reader) 엔드포인트

<details><summary>정답</summary>

정답: D
해설: 리더 엔드포인트 = 복제본에 연결 자동 분산, 복제본 추가·삭제를 따라감. 클러스터 엔드포인트는 이름과 달리 Writer 1대만 가리킴(쓰기용). 인스턴스 엔드포인트·Route 53은 복제본이 바뀔 때마다 수정 필요.
</details>

**C05-06.** Aurora Global Database에 대한 설명으로 옳은 것은? → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 보조 리전으로의 복제 지연이 보통 1초 미만이고, 리전 장애 시 보조 리전을 승격해 복구한다
- B. 모든 리전에서 동시에 쓰기를 받을 수 있다
- C. 같은 리전 안의 여러 AZ에만 복제된다
- D. 리전 간 동기 복제라 데이터 손실이 절대 없다

<details><summary>정답</summary>

정답: A
해설: Global Database = 기본 리전 1곳만 쓰기 + 보조 리전 읽기 전용, 비동기(RPO 약 1초), 승격 약 1분. 모든 리전 쓰기 = DynamoDB Global Tables.
</details>

## ③ DynamoDB

**C05-07.** 수백만 건의 주문을 저장하는 DynamoDB 테이블을 만든다. 쓰기와 읽기가 여러 파티션에 고르게 퍼지도록 하려면 파티션 키로 가장 알맞은 것은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 주문 상태 (PENDING, PAID, SHIPPED 중 하나)
- B. 주문 날짜 (예: 2026-12-16)
- C. 주문 ID (주문마다 고유한 값)
- D. 고객의 국가 코드 (KR, US 등)

<details><summary>정답</summary>

정답: C
해설: 파티션 키는 값이 다양해야(카디널리티 높게) 고르게 퍼짐. 상태·날짜·국가는 값 종류가 적거나 한 값에 몰려 핫 파티션.
</details>

**C05-08.** 파티션 키가 userId인 DynamoDB 테이블이 운영 중이다. 이제 productId로도 빠르게 조회해야 한다. 테이블은 이미 만들어져 있다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. productId를 정렬 키로 하는 LSI를 추가한다
- B. productId를 파티션 키로 하는 GSI를 추가한다
- C. Scan에 productId 필터를 걸어 조회한다
- D. 테이블을 새로 만들고 데이터를 모두 옮긴다

<details><summary>정답</summary>

정답: B
해설: 다른 속성으로 조회 + 테이블 이미 있음 = GSI(아무 때나 추가, 파티션 키도 다르게). LSI는 테이블 생성 때만, 파티션 키는 그대로라 여전히 userId 필요. Scan은 전체를 읽어 느리고 비쌈.
</details>

**C05-09.** DynamoDB에서 같은 상품 정보를 초당 수만 번 읽는다. 응답을 마이크로초 수준으로 줄이되 코드 변경은 최소로 하고 싶다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. ElastiCache for Redis를 앞에 두고 캐시 로직을 직접 구현한다
- B. RDS 읽기 복제본을 추가한다
- C. DynamoDB Global Tables를 켠다
- D. DynamoDB Accelerator(DAX)를 사용한다

<details><summary>정답</summary>

정답: D
해설: DAX = DynamoDB 전용 인메모리 캐시, API 호환이라 코드 변경 거의 없음. ElastiCache는 캐시 로직을 직접 짜야 함. Global Tables는 리전 복제.
</details>

## ④ ElastiCache + 목적별 DB

**C05-10.** 게임 서비스에 캐시가 필요하다. 실시간 순위표(정렬된 집합)를 지원하고, 노드 장애 시 다른 AZ로 자동 장애 조치되며 백업도 되어야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. ElastiCache for Redis
- B. ElastiCache for Memcached
- C. DynamoDB Accelerator(DAX)
- D. DynamoDB GSI

<details><summary>정답</summary>

정답: A
해설: 정렬된 집합·복제·Multi-AZ·백업 = Redis(Valkey). Memcached는 단순 키-값, 복제·백업 없음, 멀티스레드.
</details>

**C05-11.** 지연 로딩(Lazy Loading) 캐시 전략에 대한 설명으로 옳은 것은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. DB에 데이터를 쓸 때마다 캐시에도 함께 써서 캐시가 항상 최신이다
- B. 캐시가 DB를 완전히 대체하므로 DB가 필요 없다
- C. 캐시에 없으면 DB에서 읽어 캐시에 저장하며, 데이터가 오래될 수 있어 TTL을 함께 쓴다
- D. 처음 요청부터 캐시 미스가 절대 발생하지 않는다

<details><summary>정답</summary>

정답: C
해설: 지연 로딩(캐시 어사이드) = 미스 때 DB → 캐시. 필요한 것만 캐시, 대신 stale 가능 → TTL. A는 라이트 스루. 처음엔 반드시 미스.
</details>

**C05-12.** 소셜 서비스에서 '친구의 친구' 추천과 사용자 간 관계를 여러 단계로 빠르게 탐색해야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Amazon Redshift
- B. Amazon DocumentDB
- C. Amazon OpenSearch Service
- D. Amazon Neptune

<details><summary>정답</summary>

정답: D
해설: 관계 탐색·추천·사기 탐지 = 그래프 DB Neptune. Redshift = 데이터 웨어하우스, DocumentDB = MongoDB 호환, OpenSearch = 전문 검색·로그.
</details>
