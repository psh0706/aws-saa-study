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
> 다루는 회차: #4

**시험 가이드 키워드**: S3(멀티파트 업로드, Transfer Acceleration), EBS 볼륨 유형(gp3, io2), EFS, FSx(Windows, Lustre), 인스턴스 스토어

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

---

<a id="hp-compute"></a>
## 2. 고성능·탄력적 컴퓨팅

> 시험 가이드 Task 3.2: Design high-performing and elastic compute solutions
> 다루는 회차: #3, #6

**시험 가이드 키워드**: EC2 인스턴스 패밀리, 배치 그룹, Auto Scaling 정책, Lambda, ECS·EKS·Fargate, Batch, EMR

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

---

<a id="hp-database"></a>
## 3. 고성능 데이터베이스

> 시험 가이드 Task 3.3: Determine high-performing database solutions
> 다루는 회차: #5

**시험 가이드 키워드**: RDS·Aurora 읽기 복제본, RDS Proxy, DynamoDB(파티션 키, GSI·LSI, DAX, 온디맨드 vs 프로비저닝), ElastiCache(Redis·Memcached), 목적별 DB

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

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


관련 오답: 없음

---

<a id="hp-ingestion"></a>
## 5. 고성능 데이터 수집·변환

> 시험 가이드 Task 3.5: Determine high-performing data ingestion and transformation solutions
> 다루는 회차: #6 (Kinesis), #7 (Athena·Glue 짧게)

**시험 가이드 키워드**: Kinesis Data Streams, Data Firehose, Glue, Athena, Lake Formation, EMR, QuickSight, DataSync

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

---
