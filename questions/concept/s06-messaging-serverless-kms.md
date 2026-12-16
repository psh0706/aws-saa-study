# #6회차 개념확인문제: SQS·SNS·EventBridge·Kinesis·Lambda·API Gateway·Step Functions·KMS

## 시작 복습 (#5 약점 3패턴)

**R06-01.** 프라이빗 서브넷의 EC2 앱 서버(sg-app)가 ElastiCache for Redis(포트 6379, sg-cache)에 연결해야 한다. 꼭 필요한 규칙은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. sg-cache 인바운드 TCP 6379, 소스 sg-app
- B. sg-cache 인바운드 TCP 1024-65535, 소스 sg-app
- C. sg-app 인바운드 TCP 6379, 소스 sg-cache
- D. sg-cache 아웃바운드 TCP 1024-65535, 대상 sg-app

<details><summary>정답</summary>

정답: A
해설: 앱이 건다 → 받는 쪽(Redis) 인바운드, 포트 = 받는 쪽 서비스 포트 6379, 소스 = sg-app. 임시 포트는 stateless NACL에서만, SG는 stateful이라 응답 자동 허용.
</details>

**R06-02.** PostgreSQL로 짠 예약 시스템, JOIN SQL이 많다. 평소 한가하다가 월초에만 트래픽이 몇십 배. 코드 변경·서버 관리 최소 + 비용 맞추기. → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. DynamoDB 온디맨드 모드로 옮긴다
- B. Aurora Serverless v2 (PostgreSQL 호환)로 옮긴다
- C. RDS PostgreSQL에 읽기 복제본 5개를 상시로 둔다
- D. DynamoDB + DAX로 옮긴다

<details><summary>정답</summary>

정답: B
해설: PostgreSQL·JOIN = 관계형만 남김 → 가끔 급증·비용 = 자동 확장 Serverless v2. DynamoDB는 JOIN 불가·코드 재작성, 복제본 상시는 한가할 때도 비용.
</details>

**R06-03.** Aurora MySQL에 Writer 1 + 복제본 3. 보고서 앱이 읽기만 하는데 복제본에 고르게 나누고, 복제본 수가 바뀌어도 설정 그대로 두려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-database)
- A. 클러스터 엔드포인트
- B. 복제본 3대의 인스턴스 엔드포인트를 앱 설정에 모두 적는다
- C. 리더 엔드포인트
- D. Route 53 장애 조치 레코드로 Writer 앞에 둔 주소

<details><summary>정답</summary>

정답: C
해설: 읽기 분산 + 주소 하나 = 리더 엔드포인트. 클러스터 엔드포인트는 이름과 달리 Writer 전용.
</details>

## ① SQS·SNS·EventBridge

**C06-01.** SQS 소비자가 메시지 하나 처리에 평균 2분. 같은 메시지를 다른 소비자가 또 가져가 중복 처리가 자주 생긴다. 무엇을 조정? → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. 메시지 보관 기간을 14일로 늘린다
- B. 가시성 제한 시간(Visibility timeout)을 처리 시간보다 길게 늘린다
- C. Long polling을 켠다
- D. 지연 대기열(Delay queue)로 바꾼다

<details><summary>정답</summary>

정답: B
해설: 처리 중 숨김 시간(기본 30초)이 2분보다 짧아 다시 보임. 보관 기간은 얼마나 남느냐, Long polling은 빈 응답·비용, Delay queue는 넣은 직후 숨김.
</details>

**C06-02.** 주문 이벤트 하나를 결제·재고·알림 3개 시스템이 각자 모두 받아야 하고, 하나가 잠시 다운돼도 그 몫을 잃으면 안 된다. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. SQS 표준 큐 하나를 3개 시스템이 모두 폴링
- B. SNS 토픽 + 담당자 이메일 구독
- C. SNS 토픽 + 시스템별 SQS 큐 3개 구독
- D. SQS FIFO 큐 하나를 3개 시스템이 모두 폴링

<details><summary>정답</summary>

정답: C
해설: 각자 모두 = 1:N(SNS) + 유실 X = 큐에 쌓기 → 팬아웃. 큐 하나 공유는 먼저 가져간 한 곳만 처리. 큐는 서비스 종류마다 하나(같은 서비스 서버 여러 대는 큐 하나 공유).
</details>

**C06-03.** 주문 명령을 계좌별로 들어온 순서대로 정확히 한 번 처리, 계좌끼리는 동시 처리 OK. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. SQS FIFO 큐 + 메시지 그룹 ID = 계좌 번호
- B. SQS 표준 큐 + DLQ
- C. SNS 표준 토픽으로 처리 서버에 push
- D. EventBridge 규칙으로 처리 서버에 전송

<details><summary>정답</summary>

정답: A
해설: 순서 + 정확히 1회 = FIFO, 그룹 ID 안에서만 순서라 그룹끼리는 병렬. 나머지는 순서 보장 없음.
</details>

## ② Kinesis

**C06-04.** 수천 대 IoT 센서가 초마다 데이터 전송. 이상 감지 앱과 보관 앱이 같은 데이터를 각자 읽고, 버그 시 지난 24시간을 다시 처리해야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. SQS 표준 큐
- B. Kinesis Data Streams
- C. SNS 토픽
- D. Amazon MQ

<details><summary>정답</summary>

정답: B
해설: 읽어도 안 지워짐 + 여러 소비자 + 보관 기간 안 재처리 = KDS. SQS는 꺼내면 삭제, SNS는 저장 안 함.
</details>

**C06-05.** 웹 서버 로그를 S3에 Parquet로 바꿔 쌓기. 소비자 코드·서버 관리 X, 몇 분 늦어도 OK. → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. Kinesis Data Streams + EC2의 KCL 소비자 앱
- B. SQS 큐 + EC2 워커가 S3에 업로드
- C. AWS DataSync 예약 작업
- D. Amazon Data Firehose(Parquet 변환) → S3

<details><summary>정답</summary>

정답: D
해설: 적재 + 형식 변환 + 관리 X + 거의 실시간 = Firehose. KDS·SQS는 소비자 직접 운영, DataSync는 파일 저장소 복사.
</details>

**C06-06.** 온프레미스 Apache Kafka를 토픽·클라이언트 코드 그대로 관리형으로 옮기기. → [개념](../../notes/domain3-high-performing-architectures.md#hp-ingestion)
- A. Amazon MSK
- B. Kinesis Data Streams
- C. Amazon MQ
- D. SQS FIFO 큐

<details><summary>정답</summary>

정답: A
해설: 기존 Kafka = MSK. RabbitMQ·ActiveMQ = Amazon MQ. KDS·SQS는 API가 달라 코드 수정.
</details>

## ③ Lambda·API Gateway·Step Functions

**C06-07.** 야간 보고서 작업을 Lambda로 옮겼더니 약 25분 걸려 실패. 서버 관리 없이 돌리려면? → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. Lambda 메모리를 10GB로 올린다
- B. Lambda 제한 시간을 30분으로 늘린다
- C. 프로비저닝된 동시성을 켠다
- D. ECS Fargate 작업으로 옮기고 EventBridge 일정으로 실행한다

<details><summary>정답</summary>

정답: D
해설: Lambda 최대 15분 → 초과 작업은 Fargate(서버리스 컨테이너, 시간 제한 없음)·Batch. 메모리·동시성은 15분 상한과 무관.
</details>

**C06-08.** 매일 9시 출근 시간에 사내 API(Lambda) 첫 응답이 몇 초씩 느리다. 이 지연을 없애려면? → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. 예약 동시성을 설정한다
- B. 프로비저닝된 동시성을 설정한다
- C. Lambda 메모리를 128MB로 줄인다
- D. API 앞에 SQS 큐를 둔다

<details><summary>정답</summary>

정답: B
해설: 콜드 스타트 제거 = 미리 데워 두는 프로비저닝된 동시성. 예약 동시성은 자리 확보 + 상한(하위 DB 보호)일 뿐 데우지 않음.
</details>

**C06-09.** 결제 → 재고 차감 → 배송 요청 순서, 단계마다 재시도, 끝내 실패하면 앞 단계 취소, 주문별 진행 단계도 보고 싶다. → [개념](../../notes/domain2-resilient-architectures.md#loose-coupling)
- A. SQS 큐 3개를 차례로 연결한다
- B. Lambda 하나 안에서 세 단계를 차례로 호출한다
- C. Step Functions 상태 머신으로 단계·재시도·취소를 정의한다
- D. SNS 토픽으로 세 서비스에 동시에 보낸다

<details><summary>정답</summary>

정답: C
해설: 순서·분기·재시도·보상·상태 시각화 = Step Functions(사람 승인 대기 = 콜백 작업 토큰도 가능). Lambda 체인은 15분 제한·재시도 직접 구현.
</details>

## ④ KMS·Secrets Manager

**C06-10.** S3 암호화 키의 교체 주기·키 정책을 직접 정하고, 필요하면 비활성화, 키 사용을 CloudTrail로 감사. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. AWS 관리형 키(aws/s3)를 사용한 SSE-KMS
- B. 고객 관리형 KMS 키를 사용한 SSE-KMS
- C. SSE-S3
- D. AWS 소유 키

<details><summary>정답</summary>

정답: B
해설: 정책·교체·비활성화를 내가 = 고객 관리형 키. AWS 관리형 키는 정책 수정·공유 불가, SSE-S3·AWS 소유 키는 제어 불가.
</details>

**C06-11.** RDS MySQL 비밀번호가 코드에 하드코딩. 안전하게 보관하고 30일마다 자동 교체 + DB 반영. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. SSM Parameter Store SecureString
- B. KMS 고객 관리형 키에 비밀번호 저장
- C. Lambda 환경 변수에 저장
- D. AWS Secrets Manager + 자동 교체

<details><summary>정답</summary>

정답: D
해설: 자동 교체 = Secrets Manager. Parameter Store는 보관만, KMS는 키만 보관(값 저장소 아님).
</details>

**C06-12.** 규정상 키는 단일 테넌트 전용 HSM에, AWS도 키에 접근 불가. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. AWS CloudHSM
- B. KMS 고객 관리형 키
- C. KMS 멀티 리전 키
- D. AWS Secrets Manager

<details><summary>정답</summary>

정답: A
해설: 전용(싱글 테넌트)·고객만 키 통제 = CloudHSM. KMS는 AWS가 운영하는 공용 HSM, 멀티 리전 키는 리전 복제용.
</details>
