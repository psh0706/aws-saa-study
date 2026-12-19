# #7회차 실전문제: 보안 서비스·DR·마이그레이션·비용 최적화

보기에 이전 회차 서비스(SCP·Config·S3 엔드포인트·Route 53·MGN·Storage Gateway 등)를 섞었습니다.

## ① 보안 서비스

**P07-01.** 쇼핑몰이 CloudFront와 ALB로 서비스 중. 대형 할인 행사 전 DDoS가 우려된다. 공격 시 24시간 AWS 전문가 대응을 받고, 공격 때문에 자동 확장되어 늘어난 요금도 보상받고 싶다. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. AWS WAF에 속도 기반 규칙을 추가
- B. Auto Scaling 그룹의 최대 용량을 크게 늘림
- C. AWS Shield Advanced를 구독하고 CloudFront와 ALB를 보호 대상으로 지정
- D. CloudFront를 유지하고 기본 제공되는 Shield Standard에 의존

<details><summary>정답</summary>

정답: C
해설: 24시간 전문가(SRT) + DDoS 비용 보호 = Shield Advanced에만 있음. WAF 속도 규칙은 일부 L7 폭주만, ASG 확장은 요금만 폭증, Standard는 기본 방어뿐.
</details>

**P07-02.** Organizations로 계정 50개 운영. 모든 계정의 모든 ALB에 같은 WAF 규칙을 적용하고, 새 계정·새 ALB에도 자동 적용해야 한다. 운영 부담 최소. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. CloudFormation StackSets로 각 계정에 WAF 웹 ACL을 배포하고 ALB마다 수동으로 연결
- B. SCP로 WAF가 연결되지 않은 ALB의 생성을 거부
- C. AWS Firewall Manager 보안 정책으로 WAF 규칙을 조직 전체에 적용
- D. AWS Config 규칙으로 WAF가 없는 ALB를 탐지해 담당자에게 알림

<details><summary>정답</summary>

정답: C
해설: 여러 계정 + WAF 일괄 + 새 리소스 자동 = Firewall Manager. StackSets는 수동 연결이 남고, SCP는 API 허용·거부일 뿐 WAF를 붙여 주지 못함, Config는 탐지만.
</details>

**P07-03.** S3 정적 웹사이트를 CloudFront로 배포. S3 URL 직접 접근은 막고, 저작권 계약상 특정 국가 사용자에게는 제공하면 안 된다. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. S3 버킷을 퍼블릭으로 두고, 네트워크 ACL로 해당 국가의 IP 대역을 차단
- B. CloudFront OAC를 설정해 버킷 정책에서 CloudFront만 허용하고, CloudFront 지리적 제한으로 해당 국가 차단
- C. S3 게이트웨이 엔드포인트를 만들고 버킷 정책에 aws:SourceVpce 조건 추가
- D. 모든 객체에 미리 서명된 URL을 발급하고, Route 53 지리적 위치 라우팅으로 해당 국가 차단

<details><summary>정답</summary>

정답: B
해설: S3 직접 접근 차단 = OAC + 버킷 정책, 국가 차단 = CloudFront 지리적 제한(또는 WAF Geo match). NACL은 VPC 서브넷용이라 S3에 적용 불가, SourceVpce는 인터넷 사용자·CloudFront까지 막음, 지리적 위치 라우팅은 나누기지 차단이 아님.
</details>

## ② DR

**P07-04.** 관계형 DB 주문 시스템. 리전 전체 장애 대비 RPO 초 단위, RTO 1분 정도, 코드 변경 최소. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. Aurora 글로벌 데이터베이스를 구성하고 장애 시 보조 리전 클러스터를 승격
- B. RDS Multi-AZ 배포를 활성화
- C. 1시간마다 RDS 스냅샷을 다른 리전으로 복사
- D. DynamoDB 글로벌 테이블로 데이터 모델을 바꿔 이전

<details><summary>정답</summary>

정답: A
해설: 관계형 + RPO 초 + RTO 분 = Aurora Global Database. Multi-AZ는 같은 리전 AZ 장애용, 1시간 스냅샷은 RPO 1시간, DynamoDB 이전은 코드 대수술.
</details>

**P07-05.** 온프레미스 업무 서버 200대. 데이터 센터 재해 시 AWS에서 수 분 안에 복구, RPO 초 단위, 평소 AWS 실행 비용 최소. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. AWS Backup으로 매일 밤 온프레미스 서버를 백업
- B. AWS Application Migration Service(MGN)로 모든 서버를 AWS로 옮겨 운영
- C. Storage Gateway 볼륨 게이트웨이(저장 모드)로 디스크 스냅샷을 S3에 저장
- D. AWS Elastic Disaster Recovery로 서버 디스크를 AWS에 지속 복제

<details><summary>정답</summary>

정답: D
해설: 온프레미스 서버 DR + RPO 초 + RTO 분 = DRS(블록 단위 지속 복제, 장애 시 서버 기동). 매일 백업은 RPO 24시간, MGN은 이전용이고 상시 실행 비용, Volume Gateway는 서버를 띄워 주지 않음.
</details>

## ③ 마이그레이션

**P07-06.** 공장 영상 500TB를 S3로. 인터넷 500Mbps를 업무와 공유, 3주 안에 끝내야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. 10Gbps Direct Connect를 새로 개통해 전송
- B. AWS DataSync로 인터넷을 통해 전송
- C. AWS Snowball Edge Storage Optimized 장치 여러 대로 전송
- D. S3 Transfer Acceleration을 켜고 업로드

<details><summary>정답</summary>

정답: C
해설: 500Mbps를 100% 써도 500TB에 약 3개월 → 오프라인 Snowball. Direct Connect 개통은 수 주~수 개월, Transfer Acceleration은 거리 문제만 줄이고 대역폭은 그대로.
</details>

**P07-07.** 협력사 수십 곳이 매일 SFTP로 정산 파일을 올린다. SFTP 서버 운영을 그만두고 S3에 저장하되, 협력사 업로드 방식은 그대로. 운영 부담 최소. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. EC2에 SFTP 서버를 설치하고 S3를 마운트
- B. AWS Transfer Family로 S3를 저장소로 하는 SFTP 엔드포인트 생성
- C. Storage Gateway S3 파일 게이트웨이를 설치
- D. AWS DataSync 작업을 협력사마다 예약

<details><summary>정답</summary>

정답: B
해설: 관리형 SFTP → S3 = Transfer Family. EC2는 서버 운영, 파일 게이트웨이는 NFS·SMB, DataSync는 협력사 방식이 바뀜.
</details>

## ④ 비용 최적화

**P07-08.** EC2를 꾸준히 써서 1년 약정으로 절감하려 한다. 올해 m5 → c7g로 바꾸고, 일부는 Fargate·Lambda로 옮길 예정. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. EC2 Instance Savings Plans
- B. Standard 예약 인스턴스
- C. Compute Savings Plans
- D. 스팟 플릿

<details><summary>정답</summary>

정답: C
해설: 패밀리 변경 + Fargate·Lambda까지 = Compute Savings Plans. EC2 Instance SP는 패밀리 고정·EC2만, Standard RI는 조건 고정, 스팟은 약정 할인이 아니고 회수 위험.
</details>

**P07-09.** gp2 EBS 볼륨 수백 개. 현재 IOPS는 유지하며 스토리지 비용을 줄이려 한다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. io2 볼륨으로 변경
- B. gp3 볼륨으로 변경하고 필요한 IOPS·처리량을 지정
- C. st1(처리량 최적화 HDD) 볼륨으로 변경
- D. 인스턴스 스토어로 데이터 이전

<details><summary>정답</summary>

정답: B
해설: gp3 = GB당 약 20% 저렴 + 기본 3,000 IOPS·125MB/s를 용량과 무관하게, 성능은 따로 추가. Elastic Volumes로 온라인 전환. io2는 더 비쌈, st1은 IOPS 급락, 인스턴스 스토어는 중지 시 소실.
</details>

## 마무리: #1~#7 섞인 문제

**M07-01.** e스포츠 중계 중 시청자 투표. 초당 수십만 표, 선수별 득표 순위를 밀리초 단위로 계속 갱신해 보여 줘야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Kinesis Data Streams → Lambda → Redshift에 적재하고 QuickSight로 표시
- B. DynamoDB에 저장하고 매번 Scan 후 애플리케이션에서 정렬
- C. Kinesis Data Firehose로 S3에 적재하고 Athena로 집계
- D. ElastiCache for Redis 정렬 세트에서 ZINCRBY로 득표를 올리고 순위 조회

<details><summary>정답</summary>

정답: D
해설: 밀리초 + 순위 = Redis 정렬 세트(ZINCRBY votes 1 "선수A"). A·C는 적재·분석 경로(초~분), B의 Scan은 매번 전체 테이블을 읽음.
</details>

**M07-02.** IoT 센서 데이터를 대시보드 앱이 실시간으로 읽고, ML 팀 앱도 같은 데이터를 따로 읽는다. ML 팀은 모델을 고친 뒤 지난 7일치를 처음부터 다시 처리해야 할 때가 있다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. Kinesis Data Streams (보존 기간 7일 이상)
- B. SQS 표준 큐 하나를 두 앱이 함께 폴링
- C. SNS 주제 → 앱별 SQS 큐로 팬아웃
- D. Amazon MQ

<details><summary>정답</summary>

정답: A
해설: 여러 소비자 각자 + 재처리 = KDS. SNS → SQS 팬아웃은 각자 받기는 되지만 처리하면 삭제돼 재처리 불가, 큐 하나 공유는 메시지가 나뉨, MQ는 기존 브로커 이전용.
</details>

**M07-03.** API Gateway REST API에 특정 IP들이 초당 수천 건씩 요청해 다른 사용자까지 느려진다. 공격 IP는 계속 바뀐다. 한 IP가 일정 횟수를 넘으면 자동 차단하려면? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. VPC 네트워크 ACL에 거부 규칙 추가
- B. API Gateway 사용량 계획(usage plan)으로 API 키별 제한
- C. API Gateway에 AWS WAF 웹 ACL을 연결하고 속도 기반 규칙 적용
- D. AWS Shield Standard 활성화

<details><summary>정답</summary>

정답: C
해설: IP별 자동 제한 = WAF 속도 기반 규칙. API Gateway는 VPC 서브넷에 없어 NACL 무관 + IP가 바뀌어 수동 등록 불가, 사용량 계획은 API 키 단위, Shield Standard는 L3/L4.
</details>

**M07-04.** 기본 리전 ALB에서 서비스, DR 리전에 웜 스탠바이. 기본 리전이 응답하지 않으면 트래픽이 자동으로 DR 리전으로 가야 한다. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. Route 53 가중치 기반 라우팅 50:50
- B. Route 53 장애 조치 라우팅 + 기본 레코드에 상태 확인
- C. ALB 교차 영역 로드 밸런싱 활성화
- D. Route 53 지리적 위치 라우팅

<details><summary>정답</summary>

정답: B
해설: 장애 시 자동 전환 = 장애 조치 라우팅 + 상태 확인. 가중치는 평소에도 나눔, 교차 영역은 한 리전 안 AZ 간, 지리적 위치는 위치별 분배.
</details>

**M07-05.** RDS for MySQL에서 매일 오후 무거운 보고서 쿼리 때문에 주문 쓰기가 느려진다. 보고서는 몇 분 늦은 데이터여도 OK, 비용 최소. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Multi-AZ 대기 인스턴스에서 보고서 쿼리 실행
- B. DB 인스턴스 크기를 두 배로 키움
- C. DynamoDB로 이전
- D. 읽기 전용 복제본을 만들고 보고서 쿼리를 복제본으로 보냄

<details><summary>정답</summary>

정답: D
해설: 읽기 분리 + 약간의 지연 OK = 읽기 복제본(비동기). RDS Multi-AZ 대기는 읽기 불가, 크기 두 배는 비쌈, DynamoDB는 보고서용 JOIN·집계에 안 맞음.
</details>

**M07-06.** EC2가 암호화폐 채굴 서버와 통신하는 게 탐지되면 사람 개입 없이 즉시 그 인스턴스를 네트워크에서 격리하고 싶다. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. GuardDuty 결과 → EventBridge 규칙 → Lambda가 인스턴스 보안 그룹을 격리용으로 교체
- B. Inspector로 매일 인스턴스 취약점 스캔
- C. CloudTrail 로그를 S3에 저장하고 Athena로 매일 쿼리
- D. Macie로 S3 버킷의 민감 데이터 탐지

<details><summary>정답</summary>

정답: A
해설: 위협 탐지 + 자동 대응 = GuardDuty → EventBridge → Lambda. Inspector는 취약점, Athena 매일 쿼리는 즉시가 아님, Macie는 S3 개인정보.
</details>
