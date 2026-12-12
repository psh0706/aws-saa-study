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

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

---
