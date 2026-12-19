# 도메인 3: 고성능 아키텍처 설계 (24%)

"이 요구사항에 가장 빠르고 잘 늘어나는 서비스는?"을 묻는 도메인입니다.
각 섹션 끝의 **관련 오답**을 누르면 그 개념에서 틀린 문제로 가고, 오답 파일에서는 다시 이 섹션으로 돌아옵니다.

- 전체 오답 목록: [오답노트](../wrong-answers/README.md)

## 목차
1. [고성능·확장형 스토리지](#hp-storage)
2. [고성능·탄력적 컴퓨팅](#hp-compute)
3. [고성능 데이터베이스](#hp-database)
4. [고성능·확장형 네트워크](#hp-network)
5. [고성능 데이터 수집·변환](#hp-ingestion)

---

<a id="hp-storage"></a>
## 1. 고성능·확장형 스토리지

> 시험 가이드 Task 3.1: Determine high-performing and/or scalable storage solutions
> 다루는 회차: #4, #7(마이그레이션)

**시험 가이드 키워드**: S3(멀티파트 업로드, Transfer Acceleration), EBS 볼륨 유형(gp3, io2), EFS, FSx(Windows, Lustre), 인스턴스 스토어

**스토리지 3종류**: 블록(디스크, OS가 포맷) = EBS·인스턴스 스토어 / 파일(공유 폴더) = EFS·FSx / 객체(HTTP로 넣고 빼기) = S3

**EBS** = 같은 AZ의 EC2 1대에 붙는 네트워크 디스크(AZ에 묶인 외장하드)
- 중지해도 유지, 종료 시 루트 볼륨은 기본 삭제(DeleteOnTermination)
- 다른 AZ·리전으로 = 스냅샷(S3에 증분 저장) → 새 볼륨 / 리전은 스냅샷 복사. 암호화 안 된 볼륨 암호화도 스냅샷 복사로
- Multi-Attach = 같은 AZ 안 여러 EC2, io1/io2만. AZ를 넘는 기능 아님

| 유형 | 언제 |
|---|---|
| gp3(범용 SSD, 구 gp2) | 기본·부팅. 용량과 별개로 IOPS·처리량 설정(gp2→gp3 = 비용 절감) |
| io2 Block Express(프로비저닝 IOPS SSD, 구 io1) | 고성능 DB, 최대 256,000 IOPS, 밀리초 미만 |
| st1(처리량 HDD) | 빅데이터·로그 순차 처리 |
| sc1(콜드 HDD) | 가장 저렴, 거의 안 씀 |
- HDD는 부팅 불가. IOPS = 초당 작은 랜덤 작업 수, 처리량 = 초당 MB. 프로비저닝 = 성능을 미리 정해 예약(일관된 성능 보장)

**인스턴스 스토어**: 호스트에 물리적으로 붙은 디스크, IOPS 최고. 중지·종료·하드웨어 장애 시 소멸 → 캐시·버퍼·임시만

**EFS**: Linux용 관리형 NFS. 여러 AZ의 EC2 수백 대(+ Lambda·ECS) 동시 마운트, 자동 확장·사용량 과금, Standard/IA/Archive + 수명 주기. Windows 불가

**FSx**: Windows File Server = SMB·Active Directory / Lustre = HPC·ML, S3 연동 / NetApp ONTAP = NetApp 이전, NFS+SMB+iSCSI / OpenZFS = ZFS 이전

**하이브리드(온프레미스 ↔ AWS)**
- Storage Gateway = 온프레미스에 두는 VM·장비. '옮기기'가 아니라 '계속 연결해서 쓰기' + 로컬 캐시. 프로토콜로 가르기:
  - NFS/SMB → **S3 File Gateway**: 파일 1개 = S3 객체 1개(S3에서 보이고 Athena 분석 가능)
  - iSCSI → **Volume Gateway**: 블록 디스크라 AWS는 안의 파일을 모름. 저장 모드 = 원본 전체 로컬 + EBS 스냅샷 백업 / 캐시 모드 = 원본 S3 + 자주 쓰는 것만 로컬
  - VTL → **Tape Gateway**: 실제 테이프(LTO) 대체, 백업 소프트웨어 그대로, 가상 테이프는 S3 → Glacier·Deep Archive
- **DataSync** = 온라인 대량 이전·주기 동기화(에이전트, NFS/SMB/HDFS → S3·EFS·FSx, 변경분만, 암호화·무결성 검증, 스케줄). 반복 동기화는 무조건 이것
- **Transfer Family** = 관리형 SFTP/FTPS/FTP 입구, 뒤는 S3·EFS. 저장소가 아니라 접수 창구(파트너 SFTP 업로드)
- Snow Family = 네트워크가 없거나 너무 느릴 때의 일회성 오프라인 이전(배송 며칠) → #7

**#7: 마이그레이션**
- 7R: Rehost(그대로, MGN) / Replatform(일부 관리형: MySQL → RDS) / Refactor(재설계) / Repurchase(SaaS) / Relocate(VMware Cloud on AWS) / Retain / Retire
- 파악 = Application Discovery Service(사양·사용률·서버 간 의존성), 추적 = Migration Hub
- 서버 그대로 = MGN(디스크 지속 복제 → 테스트 → 컷오버). 원리는 DRS와 같음(이전 = MGN, 재해 대비 = DRS)
- DB = DMS(전체 로드 + CDC로 중단 최소), 엔진이 다르면 SCT(스키마·프로시저 변환) + DMS
- 파일 온라인·반복 동기화 = DataSync / 수십~수백 TB·회선 느림 = Snowball Edge(Storage Optimized = 이전, Compute Optimized = 현장 처리). 1Gbps 100%로 100TB ≈ 9~10일
- SFTP·FTPS·FTP 창구 → S3·EFS = Transfer Family / 먼 사용자의 S3 업로드 가속 = S3 Transfer Acceleration(엣지 → 백본). 다운로드 가속은 CloudFront
- Direct Connect = 지속 대량 전송, 개통 수 주~수 개월이라 급한 일회성 이전엔 오답
- S3 = 객체 저장소(HTTP API, 무제한, 11 nines). 일부 읽기(Range GET)는 되지만 일부 수정은 불가(통째 교체). 마운트·공유 편집 = EFS·FSx

관련 오답: [EBS를 다른 AZ로 = 스냅샷 (Multi-Attach는 같은 AZ만)](../wrong-answers/2026-12-12-d3-ebs-multi-attach-same-az.md), [iSCSI = Volume Gateway, 전체 로컬 = 저장 모드](../wrong-answers/2026-12-12-d3-volume-gateway-iscsi.md), [매일 반복 동기화 = DataSync (Snowball은 일회성 오프라인)](../wrong-answers/2026-12-12-d3-datasync-vs-snowball.md)

---

<a id="hp-compute"></a>
## 2. 고성능·탄력적 컴퓨팅

> 시험 가이드 Task 3.2: Design high-performing and elastic compute solutions
> 다루는 회차: #3, #6

**시험 가이드 키워드**: EC2 인스턴스 패밀리, 배치 그룹, Auto Scaling 정책, Lambda, ECS·EKS·Fargate, Batch, EMR

**Auto Scaling**
- 스케일 아웃/인 = 대수(수평), 스케일 업/다운 = 사양(수직). ASG = min / desired / max, 시작 템플릿 = 서버 설계도(AMI·유형·SG·user data)
- 상태 검사: 기본 EC2(서버만) → 앱 오류까지 교체하려면 ELB 상태 검사 켜기
- 정책: 대상 추적('CPU 50% 유지', 권장) / 단계(알람 구간별 조정량) / 단순(구식, 쿨다운) / 예약(정해진 시간) / 예측(반복 패턴 미리)
- 수명 주기 후크 = 시작·종료 직전 대기(로그 백업 등) / 웜 풀 = 초기화된 인스턴스 대기실(느린 부팅) / 혼합 인스턴스 = 온디맨드 + 스팟
- 기본 종료 정책: 인스턴스가 가장 많은 AZ에서 → 오래된 시작 템플릿 순

관련 오답: [CPU ○○% 유지 = 대상 추적 (단순 조정 아님)](../wrong-answers/2026-12-10-d3-target-tracking-vs-simple.md)

---

<a id="hp-database"></a>
## 3. 고성능 데이터베이스

> 시험 가이드 Task 3.3: Determine high-performing database solutions
> 다루는 회차: #5

**시험 가이드 키워드**: RDS·Aurora 읽기 복제본, RDS Proxy, DynamoDB(파티션 키, GSI·LSI, DAX, 온디맨드 vs 프로비저닝), ElastiCache(Redis·Memcached), 목적별 DB

**RDS** = 관리형 관계형 DB(MySQL·PostgreSQL·MariaDB·Oracle·SQL Server). 패치·백업·장애 조치는 AWS, SSH 불가(OS 접근 필요하면 RDS Custom·EC2)
- 읽기 복제본 = 읽기 분산. 비동기(복제 지연), 읽기 전용, 최대 15개, 같은 AZ·다른 AZ·다른 리전 OK, 앱이 복제본 엔드포인트로 직접 보냄, RDS에선 수동 승격
- RDS Proxy = 연결 풀. Lambda 수천 개 'too many connections' → Proxy. 장애 조치 시간 단축, Secrets Manager·IAM 인증 연동

**Aurora** = AWS가 만든 MySQL·PostgreSQL 호환 DB
- 컴퓨팅과 공유 스토리지(클러스터 볼륨) 분리: 3개 AZ에 6개 사본, 용량 자동 확장. 복제본이 같은 스토리지를 봐서 복제 지연이 매우 짧음
- Writer 1대(1개 AZ) + Aurora 복제본 최대 15대. 복제본 = 읽기 분산 + HA(자동 승격 약 30초). 복제본 개수 자동 증감 = Aurora Auto Scaling
- 엔드포인트: 클러스터 엔드포인트 = Writer(쓰기) / 리더 엔드포인트 = 복제본에 읽기 자동 분산 / 사용자 지정 = 복제본 묶음. '클러스터'라는 이름에 속지 않기
- Serverless v2 = 인스턴스 크기를 고르지 않고 ACU 범위 안에서 자동 증감(수직). 예측 불가·간헐적 트래픽
- Backtrack(Aurora MySQL) = 새 클러스터 없이 제자리 되감기 / PITR 복원 = 새 클러스터 생성 / 클론 = 현재 상태 빠른 복사(테스트용)

**DynamoDB** = 서버리스 NoSQL(키-값·문서), 한 자릿수 밀리초, 리전 안 3개 AZ 자동 복제, 항목 최대 400KB, 키 외 스키마 자유
- 기본 키 = 파티션 키(사물함 번호) 또는 파티션 키 + 정렬 키(사물함 안 순서). 파티션 키는 값이 다양하게(상태값·날짜처럼 몰리면 핫 파티션)
- Query = 파티션 키 값으로 바로 찾기 / Scan = 전체 훑기(느리고 비쌈, 필터는 읽은 뒤에 거름)
- LSI = 파티션 키 그대로 + 다른 정렬 키(같은 서랍 안 다른 정렬), 테이블 생성 때만, 강력한 일관성 가능 / GSI = 다른 파티션 키로 다시 묶기(별도 사물함실), 언제든 추가, 용량 따로, 최종적 일관성. 테이블이 이미 있으면 GSI
  - 예: Orders(userId + orderDate) → 'u1 주문을 금액순' = LSI(userId + amount), '상품 p7 주문 전부' = GSI(productId)
- 일관성: 기본 최종적 일관성 읽기, 옵션 강력한 일관성(비용 2배)
- DAX = DynamoDB 전용 인메모리 캐시, 마이크로초, API 호환이라 코드 변경 거의 없음
- Global Tables = 여러 리전 멀티 액티브(모든 리전 읽기·쓰기). Aurora Global Database는 쓰기 1개 리전
- Streams = 변경 기록 → Lambda 트리거 / TTL = 만료 항목 무료 자동 삭제 / PITR 최대 35일

**ElastiCache** = 범용 인메모리 캐시, 서브밀리초. 앱에 캐시 로직을 직접 넣어야 함(DAX와 차이)
- Redis(Valkey) = 다양한 자료구조(정렬된 집합 = 리더보드), 복제·Multi-AZ 자동 장애 조치, 백업 / Memcached = 단순 키-값, 멀티스레드, 복제·백업 없음
- 단골: RDS 앞 반복 쿼리 캐시, 세션 저장소(ASG 서버 무상태화, 스티키 세션은 서버 종료 시 세션 소멸), 리더보드
- #6: 실시간 순위·투표 집계를 밀리초로 = Redis(INCR + Sorted Set). '초당 수만 건 수집'에 끌려 Firehose·Athena(초~분 단위 분석) 고르지 않기. 조회 속도 요구부터 보기
- 지연 로딩 = 미스 때 DB → 캐시(stale 가능 → TTL) / 라이트 스루 = DB 쓸 때 캐시도 같이(항상 최신, 안 읽는 데이터도 쌓임)

**DB 고르기(키워드 → 서비스)**
| 키워드 | 서비스 |
|---|---|
| 관계형, SQL, JOIN, ACID 트랜잭션, 기존 MySQL 앱 | RDS / Aurora |
| 키-값, 스키마 유연, 초당 대량 요청·쓰기, 서버리스 | DynamoDB |
| 인메모리 캐시, 세션, 서브밀리초 | ElastiCache |
| 그래프: 친구의 친구, 추천, 사기 탐지 | Neptune |
| MongoDB 호환 | DocumentDB |
| Cassandra 호환 | Keyspaces |
| 시계열 지표 | Timestream |
| 대용량 분석·BI·집계(OLAP) | Redshift |
| 전문 검색, 로그 분석 | OpenSearch |
| 내구성 있는 인메모리 주 DB | MemoryDB |
- '예측 불가·서버리스'는 Aurora Serverless와 DynamoDB 공통 → 결정 키워드는 관계형/MySQL 호환 vs 스키마 유연/초당 대량 쓰기
- OLTP(짧은 트랜잭션 많이) = RDS·Aurora·DynamoDB / OLAP(무거운 분석) = Redshift

관련 오답: [Aurora 읽기 분산 = 리더 엔드포인트 (클러스터 엔드포인트는 Writer)](../wrong-answers/2026-12-16-d3-aurora-reader-endpoint.md), [스키마 유연 + 초당 대량 쓰기 = DynamoDB (Aurora Serverless 아님)](../wrong-answers/2026-12-16-d3-dynamodb-vs-aurora-serverless.md), [밀리초 순위·집계 = ElastiCache Redis (Firehose·Athena 아님)](../wrong-answers/2026-12-16-d3-realtime-ranking-redis-vs-athena.md)

---

<a id="hp-network"></a>
## 4. 고성능·확장형 네트워크

> 시험 가이드 Task 3.4: Determine high-performing and/or scalable network architectures
> 다루는 회차: #2, #3

**시험 가이드 키워드**: CloudFront, Global Accelerator, ELB 종류, Route 53 라우팅 정책, VPC 설계, Transit Gateway, PrivateLink, Direct Connect

**VPC 연결**
- 게이트웨이 엔드포인트: S3·DynamoDB, 라우팅 테이블 경로, 무료. NAT 비용 절감. VPC 밖(온프레미스·피어링)에서는 못 씀
- 인터페이스 엔드포인트(PrivateLink): 내 서브넷에 ENI(사설 IP), 대부분 서비스, 유료. 내 서비스 공개 = 제공자 NLB + 엔드포인트 서비스, 사용자 인터페이스 엔드포인트(CIDR 겹쳐도 OK, 한 방향)
- VPC 피어링: 1:1, CIDR 겹침 불가, 전이 불가, 다른 리전·계정 가능
- Transit Gateway: 허브, 수십 개 VPC + VPN·DX, 전이 라우팅
- Site-to-Site VPN: 인터넷 위 IPsec, 빠르고 저렴, 암호화(VGW/TGW ↔ 고객 게이트웨이)
- Direct Connect: 전용 회선, 일정한 성능, 구축 몇 주~몇 달, 기본 암호화 아님. 이중화 = DX + VPN 백업 또는 DX 2개(다른 로케이션)

**ELB** (리스너 = 받는 포트·프로토콜, 대상 그룹 = EC2·IP·Lambda 묶음)
- ALB(L7): HTTP·HTTPS·gRPC, 경로·호스트·헤더 라우팅, Lambda 대상, SSL 종료(ACM)·Cognito·WAF. 고정 IP 없음(DNS 이름), 클라이언트 IP = X-Forwarded-For
- NLB(L4): TCP·UDP·TLS, 초저지연·수백만 요청, AZ별 고정 IP·EIP, 클라이언트 IP 보존, PrivateLink 앞단
- GWLB(L3): 서드파티 방화벽·IDS 어플라이언스 체인, GENEVE 6081. 라우팅 테이블이 GWLB 엔드포인트로 끌어다 투명하게 통과
- ALB 기능 + 고정 IP = NLB 앞단(대상 = ALB) 또는 Global Accelerator(고정 IP 2개)
- 고정 세션 = ALB 쿠키(HTTP 헤더). NLB는 출발지 IP 기준. 교차 영역: ALB 기본 켜짐, NLB·GWLB 기본 꺼짐
- 등록 취소 지연(연결 드레이닝) = 진행 중 요청 마무리 후 제거
- ALB 경로 라우팅 = 어느 서버 그룹(큰 갈래), 서버 안(IIS·nginx) = 세부 갈래. ALB는 경로를 자르지 않고 그대로 전달

**Route 53**
- 라우팅 3단계: Route 53 = 이름 → 주소 대답 / 라우팅 테이블 = 목적지 IP → 다음 경유지 / ALB = URL 경로 → 대상 그룹
- 레코드: A·AAAA / CNAME(루트 도메인 불가) / 별칭 Alias(AWS 리소스, 루트 가능, 조회 무료). TTL = 캐시 유효 기간(길면 빠름·저렴, 변경 반영 느림)
- 정책: 단순(상태 검사 불가) / 가중치(카나리) / 지연 시간(가장 빠른 리전) / 장애 조치(기본·보조) / 지리 위치(국가·규정·언어, 기본 레코드) / 지리 근접(거리 + bias) / 다중 값(정상 IP 최대 8개, ELB 대체 아님) / IP 기반(CIDR)
- 빠르게 = 지연 시간, 그 나라는 거기로 = 지리 위치

관련 오답: 없음

---

<a id="hp-ingestion"></a>
## 5. 고성능 데이터 수집·변환

> 시험 가이드 Task 3.5: Determine high-performing data ingestion and transformation solutions
> 다루는 회차: #6 (Kinesis), #7 (Athena·Glue 짧게)

**시험 가이드 키워드**: Kinesis Data Streams, Data Firehose, Glue, Athena, Lake Formation, EMR, QuickSight, DataSync

**#6: 스트리밍 수집 (Kinesis·MSK)**
- SQS가 '상자 하나씩 처리하고 버리기'라면 Kinesis는 '흐르는 데이터를 녹화해 두고 여럿이 각자 돌려 보기'
- Kinesis Data Streams: 실시간(1초 이내), 샤드 단위 용량(샤드당 쓰기 초당 1MB·1,000건) 또는 온디맨드. 읽어도 안 지워짐, 보관 24시간~365일 → 여러 소비자 각자 + 재처리. 파티션 키별 순서. 소비자는 직접(Lambda, KCL)
- Amazon Data Firehose: S3·Redshift·OpenSearch·Splunk로 적재, 관리 X, 버퍼라 거의 실시간(수십 초~분), Lambda 변환·Parquet/ORC 변환·압축. 저장·재처리 X
- Managed Service for Apache Flink = 스트림 실시간 분석(SQL·Flink)
- Amazon MSK = 관리형 Apache Kafka(토픽 = 스트림, 파티션 = 샤드). 기존 Kafka 그대로. RabbitMQ·ActiveMQ는 Amazon MQ(큐 쪽)

| 키워드 | 정답 |
|---|---|
| 실시간 대량, 여러 소비자, 재처리, 파티션별 순서 | Kinesis Data Streams |
| S3·Redshift 적재, 관리 X, 몇 분 OK, 형식 변환 | Data Firehose |
| 기존 Kafka | MSK |
| 하나씩 처리 후 삭제 | SQS (Kinesis 아님) |
| 밀리초 조회·순위 | 수집 서비스가 아니라 ElastiCache Redis ([hp-database](#hp-database)) |

관련 오답: [순서 + 여러 소비자 + 재처리 = Kinesis Data Streams (SQS FIFO 아님)](../wrong-answers/2026-12-17-d3-kinesis-vs-sqs-fifo-replay.md)

---
