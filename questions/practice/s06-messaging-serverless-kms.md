# #6회차 실전문제: SQS·SNS·EventBridge·Kinesis·Lambda·API Gateway·Step Functions·KMS

보기에 이전 회차 서비스(ALB·ASG·Route 53·ElastiCache·RDS Proxy·DataSync 등)를 섞었고, 정답이 이전 회차 서비스인 문제도 있습니다.

## ① SQS·SNS·EventBridge

**P06-01.** 이미지 변환 서비스에서 웹 티어(EC2 ASG)가 업로드를 받자마자 직접 변환까지 한다. 몰리면 요청 실패. 변환은 나중에 해도 되지만 유실 X, 변환 서버는 밀린 작업량에 맞춰 늘어나야 한다. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. 변환 서버를 ALB 뒤에 두고 CPU 50% 대상 추적 정책으로 확장한다
- B. 웹 티어가 SQS 큐에 작업을 넣고, 변환 워커 ASG가 인스턴스당 밀린 메시지 수를 기준으로 확장한다
- C. 웹 티어가 작업을 ElastiCache for Redis에 저장하고 변환 서버가 읽어 간다
- D. Route 53 가중치 기반 라우팅으로 변환 서버 그룹 두 개에 업로드를 나눈다

<details><summary>정답</summary>

정답: B
해설: 나중에 해도 됨 + 유실 X = 비동기 버퍼(SQS), 확장 기준 = 인스턴스당 백로그. ALB+CPU는 여전히 동기라 쌓아 둘 곳 없음, Redis는 큐 기능(가시성·DLQ) 없는 캐시, Route 53은 나누기만.
</details>

**P06-02.** 온프레미스 주문 시스템이 RabbitMQ(AMQP)를 쓴다. 코드 변경 최소 + 브로커 서버 관리 X로 AWS 이전. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. SQS 표준 큐로 바꾸고 SQS API에 맞게 코드를 고친다
- B. EC2에 RabbitMQ를 설치하고 Multi-AZ Auto Scaling 그룹으로 운영한다
- C. Amazon MQ for RabbitMQ를 사용한다
- D. SNS 토픽으로 바꾸고 소비자를 구독시킨다

<details><summary>정답</summary>

정답: C
해설: 표준 프로토콜 그대로 + 관리형 = Amazon MQ. SQS·SNS는 코드 수정, EC2 직접 설치는 서버 관리.
</details>

**P06-03.** 어떤 EC2든 stopped 상태가 되면 즉시 Lambda를 실행해 기록. 운영 부담 최소. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. AWS Config 관리형 규칙으로 EC2 구성을 평가한다
- B. CloudTrail 로그를 S3에 저장하고 매일 Athena로 조회한다
- C. 각 EC2에 종료 시 SNS에 발행하는 스크립트를 넣는다
- D. EventBridge 규칙(EC2 상태 변경 이벤트 패턴)의 대상으로 Lambda를 지정한다

<details><summary>정답</summary>

정답: D
해설: AWS 서비스 이벤트에 즉시 반응 = EventBridge 규칙. Config는 규정 준수 평가, CloudTrail+Athena는 즉시 아님, 인스턴스 스크립트는 운영 부담.
</details>

## ② Kinesis

**P06-04.** 쇼핑몰 클릭 로그를 계속 수집해 몇 분 안에 Redshift에서 분석. 운영 부담 최소. → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. Amazon Data Firehose로 Redshift에 직접 적재한다
- B. 클릭을 RDS MySQL에 기록하고 매일 밤 Redshift로 덤프한다
- C. 클릭을 SQS에 넣고 EC2 워커가 Redshift에 한 건씩 INSERT한다
- D. Kinesis Data Streams에 넣고 EC2 ASG의 소비자 앱이 Redshift에 적재한다

<details><summary>정답</summary>

정답: A
해설: 적재 대상(Redshift·S3·OpenSearch) + 관리 X + 몇 분 = Firehose. 매일 덤프는 늦고, 한 건씩 INSERT는 Redshift에 부적합, KDS+EC2는 소비자 운영 부담.
</details>

**P06-05.** 주문 메시지를 워커 여러 대가 나눠 하나씩 처리하고 끝나면 삭제. 여러 번 실패한 메시지는 따로 분리. 순서 무관. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. Kinesis Data Streams
- B. SQS 표준 큐 + 배달 못 한 편지함(DLQ)
- C. Amazon Data Firehose
- D. SNS 토픽 + 이메일 구독

<details><summary>정답</summary>

정답: B
해설: 처리 후 삭제 + 워커 분산 + 실패 분리 = SQS + DLQ. KDS는 지우지 않는 스트림, Firehose는 적재, SNS 이메일은 사람 알림.
</details>

**P06-06.** 모바일 게임 점수가 계속 갱신되고, 상위 100명 순위를 밀리초 단위로 즉시 보여 줘야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 점수를 Kinesis Data Streams에 넣고 소비자가 매번 순위를 계산한다
- B. 점수를 Redshift에 저장하고 ORDER BY로 조회한다
- C. ElastiCache for Redis의 정렬된 집합(Sorted Set)에 점수를 저장한다
- D. Firehose로 S3에 쌓고 Athena로 조회한다

<details><summary>정답</summary>

정답: C
해설: 요구의 핵심은 수집이 아니라 '밀리초 조회' → 인메모리. 리더보드 = Redis Sorted Set. Firehose(수십 초~분 버퍼)+Athena(초 단위), Redshift(분석용)는 밀리초 불가.
</details>

## ③ Lambda·API Gateway·Step Functions

**P06-07.** 모바일 앱용 REST API. 서버 관리 X, 사용자는 Cognito 로그인, 제휴사마다 API 키를 주고 하루 호출 수 제한. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. API Gateway REST API(Cognito 권한 부여자, 사용량 계획) + Lambda
- B. ALB + Lambda 대상 그룹
- C. ALB + EC2 Auto Scaling 그룹
- D. CloudFront + S3 정적 웹 사이트

<details><summary>정답</summary>

정답: A
해설: API 키·사용량 계획·Cognito 권한 부여자 = API Gateway(REST API). ALB는 Lambda를 대상으로 쓸 수 있지만 API 관리 기능 없음.
</details>

**P06-08.** Lambda가 RDS MySQL에 연결. 이벤트 때 함수가 수백 개 동시에 떠서 too many connections 오류. 코드 변경 최소. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. DB 인스턴스를 더 큰 유형으로 바꾼다
- B. 읽기 복제본을 2개 추가한다
- C. RDS Proxy를 두고 Lambda가 프록시 엔드포인트에 연결하게 한다
- D. DB를 DynamoDB로 옮긴다

<details><summary>정답</summary>

정답: C
해설: Lambda 실행 환경마다 연결을 따로 열어 폭주 → RDS Proxy가 연결을 모아 재사용(처리량 유지). 예약 동시성으로 상한을 거는 방법도 있지만 처리량이 줄어듦.
</details>

**P06-09.** S3에 사진이 올라오면 썸네일 자동 생성. 업로드는 하루 몇 번, 불규칙. 가장 비용 효율적인 방법은? → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. EC2가 1분마다 버킷 목록을 확인해 새 사진을 처리한다
- B. S3 이벤트 알림으로 업로드 시 Lambda를 실행한다
- C. AWS DataSync 작업으로 썸네일 버킷에 복사한다
- D. 업로드를 Kinesis Data Streams로 받고 EC2 소비자가 처리한다

<details><summary>정답</summary>

정답: B
해설: 드물고 불규칙 + 비용 최소 = 쓸 때만 과금되는 이벤트 기반 Lambda. EC2 상시 가동은 낭비, DataSync는 변환 불가, KDS는 과함.
</details>

## ④ KMS·Secrets Manager

**P06-10.** 고객 관리형 KMS 키로 암호화된 EBS 스냅샷을 다른 계정에서 복원하려면? → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 스냅샷 권한에 상대 계정만 추가한다
- B. 스냅샷을 공유하고, KMS 키 정책에서 상대 계정이 키를 쓸 수 있게 허용한다
- C. 스냅샷을 AWS 관리형 키(aws/ebs)로 다시 암호화해 공유한다
- D. 스냅샷을 S3 버킷으로 내보내고 버킷 정책으로 상대 계정을 허용한다

<details><summary>정답</summary>

정답: B
해설: 암호화된 것 공유 = 물건(스냅샷) + 열쇠(키 정책) 둘 다. AWS 관리형 키는 다른 계정과 공유 불가.
</details>

**P06-11.** 프라이빗 서브넷 EC2가 Secrets Manager에서 DB 비밀번호를 읽어야 한다. 자격 증명 저장 X, 인터넷 경유 X, NAT 없음. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. EC2에 IAM 역할(인스턴스 프로파일) + Secrets Manager용 인터페이스 VPC 엔드포인트
- B. IAM 사용자 액세스 키를 EC2에 저장하고 NAT 게이트웨이를 추가한다
- C. EC2에 IAM 역할 + Secrets Manager용 게이트웨이 VPC 엔드포인트
- D. EC2를 퍼블릭 서브넷으로 옮기고 IAM 역할을 붙인다

<details><summary>정답</summary>

정답: A
해설: 자격 증명 저장 X = 역할, 인터넷 X = VPC 엔드포인트. 게이트웨이 엔드포인트는 S3·DynamoDB 두 개만(무료), 나머지 서비스는 인터페이스 엔드포인트(서브넷에 사설 IP ENI).
</details>

**P06-12.** ALB 뒤 웹 서비스에 HTTPS. 인증서 만료 신경 X, 관리 최소. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 외부 기관에서 산 인증서를 각 EC2에 설치한다
- B. 외부 인증서를 IAM에 업로드하고 매년 수동 교체한다
- C. ACM에서 공개 인증서를 발급해 ALB HTTPS 리스너에 붙인다
- D. KMS 고객 관리형 키를 ALB에 연결한다

<details><summary>정답</summary>

정답: C
해설: 인증서 자동 갱신 = ACM(ALB·CloudFront·API Gateway). KMS는 TLS 인증서가 아님.
</details>

## 마무리: #1~#6 섞인 문제

**M06-01.** 생방송 실시간 투표, 초당 수만 표. 후보별 득표 수와 순위를 밀리초 단위로 화면에. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. Amazon Data Firehose로 S3에 쌓고 Athena로 집계한다
- B. Redshift에 저장하고 GROUP BY로 집계한다
- C. ElastiCache for Redis의 카운터와 정렬된 집합으로 득표를 올리고 순위를 조회한다
- D. 표를 SQS 표준 큐에 넣고 EC2 워커가 하나씩 처리한다

<details><summary>정답</summary>

정답: C
해설: 조회 속도 요구(밀리초)부터 본다 → 인메모리만 남김 → 카운트·순위 = Redis INCR + Sorted Set. '초당 수만 건'에 끌려 수집 파이프라인(Firehose·Athena)을 고르면 함정.
</details>

**M06-02.** VPC에 연결된 Lambda(프라이빗 서브넷)가 같은 VPC의 RDS를 읽고 결과를 SQS에 보낸다. NAT 없음, 인터넷 경유 X. → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. SQS용 인터페이스 VPC 엔드포인트를 만든다
- B. SQS용 게이트웨이 VPC 엔드포인트를 만들고 라우팅 테이블에 추가한다
- C. 퍼블릭 서브넷에 NAT 게이트웨이를 만든다
- D. Lambda의 VPC 연결을 해제한다

<details><summary>정답</summary>

정답: A
해설: SQS는 인터페이스 엔드포인트(게이트웨이는 S3·DynamoDB만). NAT는 인터넷 경유, VPC 해제하면 RDS 접근 불가.
</details>

**M06-03.** Lambda 함수가 DynamoDB 테이블에 항목을 써야 한다. 보안 모범 사례에 맞는 권한 부여 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. IAM 사용자 액세스 키를 Lambda 환경 변수에 넣는다
- B. DynamoDB 테이블의 보안 그룹에서 Lambda를 허용한다
- C. IAM 사용자 액세스 키를 Secrets Manager에 넣고 Lambda가 읽어 쓴다
- D. Lambda 실행 역할에 그 테이블에 대한 dynamodb:PutItem을 허용하는 정책을 붙인다

<details><summary>정답</summary>

정답: D
해설: AWS 서비스 → AWS 서비스 권한 = IAM 역할(실행 역할, 임시 자격 증명 자동 교체). 액세스 키는 어디에 저장하든 오답. DynamoDB는 보안 그룹이 없음. Secrets Manager는 AWS 밖 비밀(DB 비밀번호·외부 API 키)용.
</details>

**M06-04.** 파트너 계정 IAM 역할에 버킷 정책으로 s3:GetObject를 허용했다. 고객 관리형 KMS 키로 SSE-KMS 암호화된 객체만 AccessDenied. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 버킷 정책에 s3:*를 허용한다
- B. KMS 키 정책에서 파트너 계정에 kms:Decrypt를 허용하고, 파트너 쪽 역할에도 kms:Decrypt 권한을 준다
- C. 객체를 SSE-C로 다시 암호화한다
- D. 버킷 버전 관리를 켠다

<details><summary>정답</summary>

정답: B
해설: SSE-KMS 객체 = S3 권한 + KMS 키 Decrypt 권한 둘 다 필요. 교차 계정이라 키 정책과 상대 IAM 양쪽 허용.
</details>

**M06-05.** 전 세계 사용자용 실시간 채팅. 서버가 접속한 클라이언트에게 먼저 보낼 수 있어야 하고, 서버 관리 X. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. API Gateway WebSocket API + Lambda + DynamoDB(연결 ID 저장)
- B. ALB + EC2 Auto Scaling 그룹에서 웹소켓 서버 운영
- C. SNS 토픽에 사용자 이메일을 구독시킨다
- D. CloudFront + S3 정적 웹 사이트

<details><summary>정답</summary>

정답: A
해설: 양방향 실시간 + 서버리스 = API Gateway WebSocket API. ALB+EC2는 서버 관리.
</details>

**M06-06.** 주문 이벤트를 고객 ID별 순서를 지켜 수집. 분석 앱 3개가 같은 이벤트를 각자 읽고, 버그가 나면 지난 7일치를 다시 처리. → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. SQS FIFO 큐, 메시지 그룹 ID = 고객 ID
- B. SNS FIFO 토픽 → 앱별 SQS FIFO 큐 3개
- C. Amazon Data Firehose → S3
- D. Kinesis Data Streams, 파티션 키 = 고객 ID, 보관 기간 7일

<details><summary>정답</summary>

정답: D
해설: 요구 체크: 순서(A·B·D) → 여러 앱 각자(B·D) → 재처리(D만). SQS 계열은 꺼내 처리하면 삭제라 재처리 불가.
</details>
