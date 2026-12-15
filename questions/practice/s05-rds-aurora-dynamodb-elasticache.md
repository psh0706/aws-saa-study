# #5회차 실전문제: RDS·Aurora·DynamoDB·ElastiCache

③·④ 실전문제와 마지막 섞인 문제는 다른 회차 서비스가 정답인 문제도 섞었습니다.

## ① RDS

**P05-01.** 쇼핑몰의 RDS PostgreSQL에서 분석팀이 매일 무거운 보고서 쿼리를 돌려 주문 처리(쓰기)가 느려진다. 애플리케이션 변경을 최소화하면서 운영 DB 부하를 줄이는 가장 알맞은 방법은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Multi-AZ를 켜고 분석팀은 대기 인스턴스에서 쿼리한다
- B. 읽기 복제본을 만들고 분석 도구가 복제본 엔드포인트에 연결하게 한다
- C. DB 인스턴스를 더 큰 유형으로 바꾼다
- D. 데이터를 DynamoDB로 옮긴다

<details><summary>정답</summary>

정답: B
해설: 읽기 분리 = 읽기 복제본, 분석 도구 주소만 변경. Multi-AZ 대기는 읽기 불가, 큰 인스턴스는 같은 서버에서 계속 경쟁, DynamoDB 이전은 앱 전체 수정.
</details>

**P05-02.** 감사에서 암호화되지 않은 RDS MySQL 인스턴스가 지적됐다. 이 DB의 데이터를 KMS로 저장 시 암호화된 상태로 만들려면? → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 콘솔에서 인스턴스를 수정해 암호화 옵션을 켠다
- B. 암호화된 읽기 복제본을 만든 뒤 승격한다
- C. 스냅샷을 만들고, KMS 키로 암호화하며 복사한 뒤, 그 스냅샷으로 새 인스턴스를 복원한다
- D. 테이블마다 SSE-S3 암호화를 켠다

<details><summary>정답</summary>

정답: C
해설: RDS 암호화는 생성 때만. 기존 DB = 스냅샷 → 암호화 복사 → 복원(EBS와 같은 패턴). 암호화 안 된 원본의 복제본은 암호화 불가. SSE-S3는 S3 기능.
</details>

**P05-03.** 서울 리전의 RDS MySQL이 리전 전체 장애에도 버텨야 한다. 데이터 손실은 몇 분 이내, 복구도 빨라야 하며 비용은 적당해야 한다. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 도쿄 리전에 교차 리전 읽기 복제본을 만들고, 장애 시 승격한다
- B. Multi-AZ를 켠다
- C. 자동 백업 보존 기간을 35일로 늘린다
- D. 서울 리전에 읽기 복제본을 5개 만든다

<details><summary>정답</summary>

정답: A
해설: 리전 장애 = 다른 리전 사본. 교차 리전 복제본 + 승격. Multi-AZ·같은 리전 복제본은 리전과 함께 죽고, 백업은 같은 리전 + 복원 느림.
</details>

## ② Aurora

**P05-04.** 새 사내 앱은 MySQL 호환 DB가 필요하다. 트래픽은 예측이 어렵고, 하루 몇 시간만 몰리고 나머지는 거의 없다. 용량 관리 부담과 비용을 최소화하려면? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-database)
- A. 가장 큰 Aurora 프로비저닝 인스턴스를 띄워 둔다
- B. RDS MySQL 3년 예약 인스턴스를 구매한다
- C. Aurora Serverless v2를 사용한다
- D. EC2에 MySQL을 직접 설치하고 Auto Scaling을 건다

<details><summary>정답</summary>

정답: C
해설: 관계형 + 예측 불가·간헐적 + 관리 최소 = Aurora Serverless v2(용량 ACU 자동 증감). 예약 인스턴스는 꾸준한 부하용, EC2 직접 설치는 관리 최대.
</details>

**P05-05.** MySQL 호환 DB를 쓰는 서비스가 유럽·아시아로 확장한다. 각 지역 사용자의 읽기 지연을 낮추고, 기본 리전 장애 시 RPO 약 1초, RTO 약 1분으로 복구해야 한다. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. RDS MySQL Multi-AZ
- B. RDS 스냅샷을 매시간 다른 리전에 복사
- C. DynamoDB Global Tables
- D. Aurora Global Database

<details><summary>정답</summary>

정답: D
해설: 관계형(MySQL 호환) + 리전 간 읽기 + RPO 1초·RTO 1분 = Aurora Global Database. Multi-AZ는 리전 안, 스냅샷은 손실 최대 1시간, DynamoDB는 MySQL 호환 아님.
</details>

**P05-06.** 개발자가 Aurora MySQL 운영 클러스터에서 실수로 테이블을 삭제했다. 새 클러스터를 만들지 않고 같은 클러스터를 10분 전 상태로 가장 빠르게 되돌리려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Aurora Backtrack으로 클러스터를 10분 전으로 되감는다
- B. 특정 시점 복구(PITR)로 10분 전 시점을 복원한다
- C. Aurora 복제본을 승격한다
- D. 클러스터를 클론해 테이블을 가져온다

<details><summary>정답</summary>

정답: A
해설: 제자리 되감기 = Backtrack(Aurora MySQL). PITR은 새 클러스터가 생김. 복제본은 삭제도 즉시 반영, 클론은 현재 상태 복사.
</details>

## ③ DynamoDB (보기 섞음)

**P05-07.** 수백만 개 IoT 센서가 초당 수십만 건의 측정값을 보낸다. 센서 ID와 시각으로 조회하고, 센서 종류마다 속성이 다르다. 트래픽은 예측하기 어렵고 서버 관리는 하고 싶지 않다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. DynamoDB 온디맨드 모드 (파티션 키 센서 ID, 정렬 키 시각)
- B. RDS MySQL에 읽기 복제본 5개
- C. Aurora Serverless v2
- D. Amazon EFS에 센서별 파일로 저장

<details><summary>정답</summary>

정답: A
해설: 속성이 다름(스키마 유연) + 초당 대량 쓰기 + 키 조회 = DynamoDB. Aurora는 Writer 1대라 쓰기 확장 한계, 읽기 복제본은 읽기만 늘림. '예측 불가·서버리스'는 Aurora Serverless와 공통 키워드라 결정 키워드가 아님.
</details>

**P05-08.** 글로벌 모바일 게임의 플레이어 프로필(키-값)을 미국·유럽·아시아 사용자 모두가 자기 지역에서 읽고 쓸 때 지연이 낮아야 한다. 한 리전이 장애 나도 다른 리전에서 계속 쓰기가 되어야 한다. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. Aurora Global Database
- B. DynamoDB Global Tables
- C. RDS 교차 리전 읽기 복제본
- D. CloudFront로 프로필 API 응답을 캐시

<details><summary>정답</summary>

정답: B
해설: 모든 리전 읽기·쓰기(멀티 액티브) = DynamoDB Global Tables. Aurora Global은 쓰기 1개 리전, RDS 복제본은 읽기 전용, CloudFront는 읽기 캐시.
</details>

**P05-09.** 주문·결제·재고 테이블을 여러 개 JOIN하는 복잡한 SQL과 ACID 트랜잭션이 많은 기존 MySQL 앱을 AWS로 옮긴다. 관리형이어야 하고 AZ 장애에도 버텨야 한다. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. DynamoDB에 GSI를 여러 개 만든다
- B. DynamoDB에 DAX를 붙인다
- C. 데이터를 S3에 두고 Athena로 쿼리한다
- D. Aurora MySQL을 쓰고 다른 AZ에 Aurora 복제본을 둔다

<details><summary>정답</summary>

정답: D
해설: JOIN·트랜잭션·기존 MySQL = 관계형(Aurora). Aurora HA = 다른 AZ 복제본(자동 승격). DynamoDB는 JOIN 없음, Athena는 분석용.
</details>

## ④ ElastiCache + 목적별 DB (보기 섞음)

**P05-10.** 웹 앱이 ALB 뒤 Auto Scaling 그룹에서 돈다. 스케일 인으로 인스턴스가 종료되면 그 인스턴스에 로그인했던 사용자가 로그아웃된다. 세션을 서브밀리초로 읽으면서 인스턴스가 사라져도 유지하려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. ALB 스티키 세션(고정 세션)을 켠다
- B. 세션 데이터를 ElastiCache for Redis에 저장한다
- C. 각 인스턴스의 EBS 볼륨에 세션 파일을 저장한다
- D. 각 인스턴스의 인스턴스 스토어에 세션을 저장한다

<details><summary>정답</summary>

정답: B
해설: 세션을 서버 밖(ElastiCache)에 두면 서버는 무상태. 스티키 세션은 그 서버가 종료되면 세션도 사라짐. EBS·인스턴스 스토어는 인스턴스별.
</details>

**P05-11.** RDS MySQL에 같은 상품 조회 쿼리가 반복돼 읽기 부하가 높다. 응답을 서브밀리초로 줄이고 싶고 앱 코드는 수정할 수 있다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-database)
- A. RDS 앞에 ElastiCache를 두고 쿼리 결과를 캐시한다
- B. DynamoDB Accelerator(DAX)를 RDS 앞에 둔다
- C. RDS 읽기 복제본을 3개 추가한다
- D. RDS Multi-AZ를 켠다

<details><summary>정답</summary>

정답: A
해설: 서브밀리초 + 코드 수정 가능 = ElastiCache. DAX는 DynamoDB 전용, 읽기 복제본은 디스크 DB라 밀리초, Multi-AZ는 HA.
</details>

**P05-12.** 수년 치 판매 데이터(페타바이트)를 지역·상품·기간별로 집계하는 복잡한 분석 쿼리를 BI 대시보드에서 돌려야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. DynamoDB에 GSI를 추가해 집계한다
- B. Amazon Redshift
- C. ElastiCache for Memcached
- D. Aurora에 읽기 복제본 15개

<details><summary>정답</summary>

정답: B
해설: 대용량 분석(OLAP) = Redshift(데이터 웨어하우스). 운영 DB(OLTP)인 Aurora·DynamoDB에서 무거운 분석 X.
</details>

## 마무리: #1~#5 섞인 문제

**M05-01.** Linux 클러스터 소프트웨어를 쓰는 EC2 3대가 같은 AZ에 있다. 세 인스턴스가 하나의 블록 볼륨에 동시에 읽고 써야 하며 지연이 매우 낮아야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. gp3 EBS 볼륨에 Multi-Attach를 켠다
- B. io2 EBS 볼륨에 Multi-Attach를 켠다
- C. S3 버킷을 세 인스턴스에 마운트한다
- D. 한 인스턴스의 인스턴스 스토어를 나머지 둘과 공유한다

<details><summary>정답</summary>

정답: B
해설: 같은 AZ + 블록 동시 공유 = io2 Multi-Attach(io1·io2만, gp3 불가). AZ를 넘으면 EFS.
</details>

**M05-02.** 온프레미스 앱이 iSCSI 볼륨의 전체 데이터에 낮은 지연으로 접근해야 하고, 데이터는 AWS에 비동기로 백업(EBS 스냅샷)되어야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. S3 File Gateway
- B. Volume Gateway 캐시(Cached) 모드
- C. AWS DataSync
- D. Volume Gateway 저장(Stored) 모드

<details><summary>정답</summary>

정답: D
해설: iSCSI → Volume Gateway, 전체 로컬 → 저장 모드. 캐시 모드는 원본 S3, DataSync는 옮기기 도구.
</details>

**M05-03.** 프라이빗 서브넷의 EC2가 대량의 데이터를 S3에 올린다. 인터넷을 거치지 않아야 하고 데이터 처리 비용을 최소화해야 한다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-network)
- A. S3용 VPC 게이트웨이 엔드포인트를 만들고 라우팅 테이블에 추가한다
- B. 퍼블릭 서브넷에 NAT 게이트웨이를 두고 경유한다
- C. EC2에 퍼블릭 IP를 붙이고 인터넷 게이트웨이로 보낸다
- D. Direct Connect를 연결한다

<details><summary>정답</summary>

정답: A
해설: S3·DynamoDB = 무료 게이트웨이 엔드포인트. NAT는 데이터 처리 요금, IGW는 인터넷 경유, Direct Connect는 온프레미스용.
</details>

**M05-04.** Aurora MySQL 클러스터의 복제본이 Auto Scaling으로 2~6대 사이에서 바뀐다. 보고서 앱의 읽기를 복제본들에 나눠 보내되 복제본 수가 바뀌어도 설정을 고치지 않으려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 클러스터 엔드포인트
- B. 각 복제본의 인스턴스 엔드포인트
- C. 리더 엔드포인트
- D. Aurora 앞에 둔 ALB의 DNS 이름

<details><summary>정답</summary>

정답: C
해설: 읽기 분산 = 리더 엔드포인트. 클러스터 엔드포인트 = Writer만. ALB는 DB 앞에 두지 않음.
</details>

**M05-05.** 앱 로그를 S3에 쌓는다. 처음 30일은 자주 보고, 이후엔 거의 안 보지만 감사 때는 즉시(밀리초) 꺼내 봐야 하며, 1년 뒤에는 삭제해도 된다. 여러 AZ 내구성 + 최소 비용. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. 30일 뒤 S3 Glacier Deep Archive로 전환, 365일 뒤 삭제
- B. 30일 뒤 S3 Standard-IA로 전환, 365일 뒤 삭제
- C. 30일 뒤 S3 Glacier Flexible Retrieval로 전환, 365일 뒤 삭제
- D. 30일 뒤 EBS Cold HDD(sc1) 볼륨으로 옮김

<details><summary>정답</summary>

정답: B
해설: 밀리초 + 다중 AZ + 가끔 = Standard-IA, 수명 주기로 전환·만료. Glacier Flexible·Deep Archive는 복원 대기.
</details>

**M05-06.** 프라이빗 서브넷의 EC2(보안 그룹 sg-app)가 RDS MySQL(포트 3306, 보안 그룹 sg-db)에 연결해야 한다. 필요한 최소 규칙은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. sg-db에 인바운드 TCP 3306, 소스 sg-app
- B. sg-db에 아웃바운드 TCP 3306, 대상 sg-app
- C. sg-db에 인바운드 TCP 1024-65535, 소스 sg-app
- D. sg-app에 인바운드 TCP 3306, 소스 sg-db

<details><summary>정답</summary>

정답: A
해설: EC2가 DB로 건다 → DB 입장 인바운드, 포트 = 받는 쪽 3306, 소스 = 앱 SG. SG는 stateful이라 응답·임시 포트(1024-65535) 신경 X. 임시 포트는 NACL에서만.
</details>
