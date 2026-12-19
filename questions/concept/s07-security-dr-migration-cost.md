# #7회차 개념확인문제: 보안 서비스·DR·마이그레이션·비용 최적화

## 시작 복습 (#6 약점 3패턴)

**R07-01.** 온라인 퀴즈 게임에서 점수가 초당 수만 건씩 갱신된다. 앱 화면에 상위 100명 순위를 밀리초 단위 지연으로 계속 보여 줘야 한다. 가장 적합한 설계는? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Kinesis Data Firehose로 점수를 S3에 적재하고 Athena로 순위 쿼리
- B. RDS for MySQL에 저장하고 ORDER BY 쿼리를 읽기 복제본에서 실행
- C. ElastiCache for Redis의 정렬 세트(sorted set)에 점수를 저장하고 순위 조회
- D. Redshift에 적재하고 QuickSight 대시보드로 순위 표시

<details><summary>정답</summary>

정답: C
해설: 요구의 마지막 동작이 '앱 화면이 밀리초로 조회'. Firehose는 버퍼에 모아 파일로 쓰는 거의 실시간 적재, Athena는 쿼리마다 S3 파일을 스캔(초 단위) → 분석용. Redis 정렬 세트는 점수 순으로 정렬된 채 메모리에 있음(ZADD, ZREVRANGE 0 99, ZREVRANK). RDS ORDER BY는 매번 정렬 + 대량 쓰기 부담, Redshift는 분석 DW.
</details>

**R07-02.** EC2 앱이 S3 버킷과 DynamoDB 테이블에 접근해야 한다. 보안 팀은 장기 자격 증명 금지를 요구한다. 가장 안전한 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 필요한 권한을 가진 IAM 역할을 만들어 인스턴스 프로파일로 EC2에 연결
- B. IAM 사용자의 액세스 키를 Secrets Manager에 저장하고 앱이 시작할 때 읽어 오기
- C. IAM 사용자의 액세스 키를 EC2 사용자 데이터에서 환경 변수로 설정
- D. S3 버킷 정책에 Principal "*"를 넣고 VPC 엔드포인트 조건으로 제한

<details><summary>정답</summary>

정답: A
해설: 서비스 간 권한 = IAM 역할(STS 임시 자격 증명). 액세스 키는 어디에 저장해도 장기 자격 증명. D는 S3만 해결되고 "*"는 최소 권한 위반.
</details>

**R07-03.** 클릭스트림 이벤트를 실시간 분석 앱과 사기 탐지 앱이 각각 독립적으로 읽어야 한다. 분석 앱에 버그가 생기면 지난 3일치를 처음부터 다시 처리해야 한다. 가장 적합한 서비스는? → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. SQS FIFO 큐에 이벤트를 넣고 두 앱이 같은 큐를 폴링
- B. SNS 표준 주제로 발행하고 두 앱의 Lambda가 구독
- C. SQS 표준 큐 + 배달 못 한 편지 대기열(DLQ)
- D. Kinesis Data Streams에 넣고 보존 기간을 3일 이상으로 늘림

<details><summary>정답</summary>

정답: D
해설: '각각 독립적으로 전부 읽기' + '다시 처리' = KDS(읽어도 보존, 소비자마다 위치 따로). 문제의 'OO 앱'은 KDS의 소비자라는 뜻이지 SQS 힌트가 아님. SQS는 같은 큐를 두 앱이 폴링하면 메시지가 나뉘고 처리 후 삭제, SNS는 저장 X, DLQ는 실패 메시지만.
</details>

## ① 보안 서비스

**C07-01.** ALB 뒤 웹 앱의 로그인 폼으로 SQL 인젝션 공격이 들어온다. 코드 수정 전에 요청 단계에서 차단하려면? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. AWS Shield Standard
- B. ALB 보안 그룹의 인바운드 규칙 수정
- C. Amazon GuardDuty
- D. AWS WAF 웹 ACL을 ALB에 연결하고 SQL 인젝션 규칙 적용

<details><summary>정답</summary>

정답: D
해설: SQL 인젝션 = L7 요청 내용 = WAF. Shield Standard는 L3/L4 DDoS, 보안 그룹은 IP·포트만, GuardDuty는 탐지만.
</details>

**C07-02.** S3 버킷 수백 개 중 신용카드 번호·주민등록번호가 든 객체가 어디 있는지 자동으로 찾아야 한다. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. Amazon Inspector
- B. Amazon Macie
- C. AWS Config
- D. Amazon Detective

<details><summary>정답</summary>

정답: B
해설: S3 + 개인정보(PII) = Macie. Inspector = 취약점(CVE), Config = 리소스 설정, Detective = 사고 원인 조사.
</details>

**C07-03.** 비정상 API 호출이나 알려진 악성 IP와 통신하는 EC2를 탐지하고 싶다. 인스턴스에 에이전트를 설치하면 안 된다. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. Amazon GuardDuty
- B. Amazon Inspector
- C. AWS CloudTrail만 활성화
- D. AWS Shield Advanced

<details><summary>정답</summary>

정답: A
해설: GuardDuty가 CloudTrail·VPC 흐름 로그·DNS 로그를 알아서 분석(에이전트 X). Inspector는 약점 점검(EC2는 SSM 에이전트), CloudTrail은 기록만, Shield는 DDoS.
</details>

## ② DR

**C07-04.** RDS를 4시간마다 스냅샷으로 백업해 다른 리전에 복사한다. 리전 장애 시 최대 4시간치 데이터를 잃을 수 있다. 이 4시간은? → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. RTO 4시간
- B. RPO 4시간
- C. RTO와 RPO 모두 4시간
- D. 가용성 SLA 4시간

<details><summary>정답</summary>

정답: B
해설: RPO = 잃어도 되는 데이터(마지막 복구 시점과 사고 사이 간격), RTO = 복구에 걸리는 시간. 둘 다 짧을수록 더 자주 복사·더 많이 켜 둬야 해서 비쌈.
</details>

**C07-05.** DR 리전에서 DB 복제본만 항상 실행하고, 앱 서버는 AMI만 준비했다가 장애 시 ASG 용량을 늘려 시작한다. 이 전략은? → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 백업 및 복원
- B. 웜 스탠바이
- C. 파일럿 라이트
- D. 다중 사이트 액티브-액티브

<details><summary>정답</summary>

정답: C
해설: 핵심(DB)만 켜 둠 = 파일럿 라이트. 웜 스탠바이는 앱 서버까지 작게 켜져 있음, 백업·복원은 아무것도 안 켬, 액티브-액티브는 전부 실제 크기.
</details>

## ③ 마이그레이션

**C07-06.** 온프레미스 Oracle DB를 Aurora PostgreSQL로 옮긴다. 저장 프로시저가 많고, 이전 중 서비스 중단은 최소화해야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. AWS DMS만 사용해 전체 로드 실행
- B. Snowball Edge로 DB 덤프 파일을 보내 복원
- C. AWS DataSync로 DB 데이터 파일을 복사
- D. AWS SCT로 스키마를 변환하고 AWS DMS로 전체 로드 + 변경 데이터 캡처(CDC)

<details><summary>정답</summary>

정답: D
해설: 엔진이 다름 = SCT로 스키마·프로시저 변환, 중단 최소 = DMS 전체 로드 + CDC. 덤프·파일 복사는 이후 변경을 못 따라감.
</details>

**C07-07.** 온프레미스 서버 150대를 코드·구성 변경 없이 최대한 빨리 AWS로 옮긴다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. AWS Application Migration Service(MGN)
- B. AWS Elastic Beanstalk로 애플리케이션 재배포
- C. AWS Application Discovery Service
- D. AWS Database Migration Service(DMS)

<details><summary>정답</summary>

정답: A
해설: 리호스트(lift-and-shift) = MGN(디스크 지속 복제 → 컷오버). Beanstalk = 리플랫폼, Discovery = 파악만, DMS = DB 전용.
</details>

## ④ 비용 최적화

**C07-08.** 매일 밤 영상 인코딩 배치. 중단돼도 체크포인트부터 다시 시작 가능, 몇 시간 늦어도 OK. 가장 저렴한 구매 옵션은? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. 스팟 인스턴스
- B. 온디맨드 인스턴스
- C. 3년 Standard 예약 인스턴스
- D. 전용 호스트

<details><summary>정답</summary>

정답: A
해설: 중단 가능 + 최저가 = 스팟(최대 90%). 밤에만 도는 작업에 24시간 3년 약정은 낭비, 전용 호스트는 라이선스용.
</details>

**C07-09.** 프라이빗 서브넷 EC2가 NAT 게이트웨이를 통해 같은 리전 S3에 매일 수 TB를 올린다. NAT 처리 요금이 크다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-network)
- A. AZ마다 NAT 게이트웨이를 하나씩 추가
- B. S3 인터페이스 엔드포인트를 만들어 사용
- C. S3 Transfer Acceleration 활성화
- D. S3 게이트웨이 엔드포인트를 만들고 프라이빗 서브넷 라우팅 테이블에 연결

<details><summary>정답</summary>

정답: D
해설: S3·DynamoDB + VPC 안 + 비용 = 게이트웨이 엔드포인트(무료). 인터페이스 엔드포인트는 시간당·GB당 요금, Transfer Acceleration은 먼 거리 업로드용 추가 요금.
</details>
