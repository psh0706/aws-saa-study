# 도메인 4: 비용 최적화 아키텍처 설계 (20%)

"요구사항을 지키면서 가장 싸게"를 묻는 도메인입니다. 각 회차에서 비용 관점도 같이 봅니다.
각 섹션 끝의 **관련 오답**을 누르면 그 개념에서 틀린 문제로 가고, 오답 파일에서는 다시 이 섹션으로 돌아옵니다.

- 전체 오답 목록: [오답노트](../wrong-answers/README.md)

## 목차
1. [비용 최적화 스토리지](#cost-storage)
2. [비용 최적화 컴퓨팅](#cost-compute)
3. [비용 최적화 데이터베이스](#cost-database)
4. [비용 최적화 네트워크](#cost-network)

---

<a id="cost-storage"></a>
## 1. 비용 최적화 스토리지

> 시험 가이드 Task 4.1: Design cost-optimized storage solutions
> 다루는 회차: #4, #7

**시험 가이드 키워드**: S3 스토리지 클래스·수명 주기·Intelligent-Tiering, EBS 유형 선택, 백업 보존 정책, Storage Gateway

**S3 스토리지 클래스** (자주 꺼낼수록 저장비↑ 꺼내는 비용↓, 내구성은 모두 11 nines)

| 클래스 | 언제 | 꺼내는 속도 | 최소 보관 |
|---|---|---|---|
| Standard | 자주 접근 | 밀리초 | 없음 |
| Intelligent-Tiering | 접근 패턴 모름·바뀜 | 밀리초(기본 계층) | 없음 |
| Standard-IA | 가끔, 꺼낼 땐 바로 | 밀리초 | 30일 |
| One Zone-IA | 가끔 + 재생성 가능(AZ 1개) | 밀리초 | 30일 |
| Glacier Instant Retrieval | 분기 1회쯤, 바로 | 밀리초 | 90일 |
| Glacier Flexible Retrieval | 몇 분~몇 시간 OK | 1-5분 ~ 12시간 | 90일 |
| Glacier Deep Archive | 규정 장기 보관, 최저가 | 12 ~ 48시간 | 180일 |
- Standard vs Intelligent-Tiering = 고정 요금제 vs 사용량 보고 자동 할인 요금제(소액 모니터링 요금, 검색 요금 없음). 자주 쓰는 게 확실하면 Standard
- Intelligent-Tiering의 '계층' = 클래스 안의 가격 칸(건물 안 층). 30일 안 읽으면 드문 접근, 90일이면 아카이브 즉시 접근, 읽으면 복귀. 속도는 모두 밀리초
- IA = 꺼낼 때 검색 요금. One Zone-IA = 썸네일·변환본·두 번째 사본처럼 잃어도 다시 만들 수 있는 것만
- Glacier Flexible·Deep Archive = 바로 다운로드 불가, 복원 요청 후 대기(시간 = 복원 대기 시간)
- 최소 보관 기간 = 최소 요금 기간(계약 같은 것). 언제든 꺼내거나 지울 수 있지만 남은 일수도 청구 → 금방 지울 임시 파일을 IA·Glacier에 넣는 건 함정

**#7: EBS·백업 비용**
- gp2 → gp3: GB당 약 20% 저렴, 기본 3,000 IOPS·125MB/s를 용량과 무관하게, 성능은 따로 추가. Elastic Volumes로 온라인 전환. (gp2는 GB당 3 IOPS라 IOPS 때문에 용량을 사야 했음)
- 오래된 스냅샷 정리 = Data Lifecycle Manager 또는 AWS Backup 보존 정책. 연결 안 된 EBS·EIP도 요금

**수명 주기 규칙**: 전환(N일 후 다른 클래스) + 만료(N일 후 삭제, 이전 버전, 미완료 멀티파트). 접두사·태그로 대상 지정. Standard → IA는 최소 30일 후. 날짜 기준 한 방향(읽으면 올려주는 건 Intelligent-Tiering)

관련 오답: 없음

---

<a id="cost-compute"></a>
## 2. 비용 최적화 컴퓨팅

> 시험 가이드 Task 4.2: Design cost-optimized compute solutions
> 다루는 회차: #3, #7

**시험 가이드 키워드**: 온디맨드·예약·Savings Plans·스팟, 적정 크기, Auto Scaling, Lambda·Fargate 선택, Graviton

**EC2 구매 옵션** (같은 서버, 다른 요금 계약)
- 온디맨드: 약정 없음, 가장 비쌈, 회수 없음 → 짧고 예측 불가, 중단 불가
- 예약 인스턴스(RI): 1·3년, 유형·리전 약정. Standard(변경 불가, 할인 큼) / Convertible(유형 변경 가능)
- Savings Plans: 1·3년 '시간당 $X' 금액 약정. Compute SP = 패밀리·리전·OS 무관 + Lambda·Fargate / EC2 Instance SP = 패밀리·리전 고정, 할인 더 큼
- 스팟: 최대 약 90% 할인, 2분 경고 후 회수 → 배치·분석·CI 등 중단 가능 작업만
- 전용 호스트: 물리 서버 통째, 소켓·코어 가시성·배치 제어 → BYOL, 규제. 전용 인스턴스 = 하드웨어 분리만(가시성 없음)
- 온디맨드 용량 예약: 특정 AZ 용량 보장, 할인 없음, 기간 약정 없음(할인은 SP·RI와 결합)
- 단골 조합: 기본 부하(baseline) = RI·SP, 급증분(spike) = 온디맨드(중단 불가) 또는 스팟(중단 가능)

**#7: 적정 크기·비용 도구**
- ASG 혼합 인스턴스 정책 = 기본은 온디맨드(+SP), 늘어나는 부분은 스팟
- Compute Optimizer = EC2·ASG·EBS·Lambda 메모리·ECS on Fargate 적정 크기 추천
- Graviton(이름에 g: m7g, c7g) = AWS 자체 ARM CPU, 가격 대비 성능 최대 40%↑, 전력↓. 코드가 ARM에서 돌아가야 함. Lambda·Fargate·RDS·ElastiCache에도
- Cost Explorer(보기·예측·RI/SP 추천), Budgets(알림 + Budget Actions 자동 조치), Cost Anomaly Detection(급증 감지), 비용 할당 태그(활성화 필요), CUR/Data Exports(가장 상세 → S3·Athena), Trusted Advisor(놀고 있는 리소스)
- 가끔 실행 = Lambda·EventBridge 스케줄 + Fargate, 개발 서버는 밤·주말에 끄기

관련 오답: 없음

---

<a id="cost-database"></a>
## 3. 비용 최적화 데이터베이스

> 시험 가이드 Task 4.3: Design cost-optimized database solutions
> 다루는 회차: #5, #7

**시험 가이드 키워드**: DynamoDB 용량 모드, Aurora Serverless, RDS 예약 인스턴스, 캐시로 읽기 비용 줄이기, 백업 보존

- 들쭉날쭉·예측 불가 관계형 = Aurora Serverless v2(사용한 ACU만큼) / 꾸준한 부하 = RDS·Aurora 예약 인스턴스
- DynamoDB 용량: 예측 불가·새 서비스 = 온디맨드(요청당 과금) / 예측 가능·꾸준 = 프로비저닝(RCU·WCU) + Auto Scaling(예약 용량으로 추가 할인)
- 반복 읽기를 캐시로 줄이기: RDS 앞 ElastiCache, DynamoDB 앞 DAX → 더 큰 DB 인스턴스·복제본보다 싸게 읽기 부하 감소
- 만료 데이터 정리 = DynamoDB TTL(무료 자동 삭제). 분석은 운영 DB 대신 Redshift·Athena로 분리
- 백업 보존: 자동 백업 1~35일(그 이상은 수동 스냅샷·AWS Backup 보존 정책)

관련 오답: 없음

---

<a id="cost-network"></a>
## 4. 비용 최적화 네트워크

> 시험 가이드 Task 4.4: Design cost-optimized network architectures
> 다루는 회차: #2, #7

**시험 가이드 키워드**: 데이터 전송 요금, NAT 게이트웨이 비용, VPC 게이트웨이 엔드포인트(S3·DynamoDB), CloudFront로 송신 비용 절감, Direct Connect vs VPN

- 들어오는 데이터 무료, 인터넷으로 나가는 데이터 유료. 같은 AZ 프라이빗 IP = 무료, AZ 간 = 양방향 유료, 리전 간 = 유료 (Multi-AZ 고가용성은 감수, '비용만' 물을 때만 같은 AZ)
- NAT 게이트웨이 = 시간당 + 처리 GB당. NAT 통해 S3·DynamoDB로 대량 전송 → 게이트웨이 엔드포인트(무료). 인터페이스 엔드포인트는 유료
- CloudFront = 오리진 송신량 감소 + 전송 단가 저렴
- 지속 대량 전송 = Direct Connect(GB당 전송 단가 낮음), 급하고 적은 양 = Site-to-Site VPN

관련 오답: 없음

---
