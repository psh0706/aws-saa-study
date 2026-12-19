# 도메인 2: 복원력 있는 아키텍처 설계 (26%)

"장애가 나도 계속 돌아가나, 부하가 늘어도 버티나"를 묻는 도메인입니다.
각 섹션 끝의 **관련 오답**을 누르면 그 개념에서 틀린 문제로 가고, 오답 파일에서는 다시 이 섹션으로 돌아옵니다.

- 전체 오답 목록: [오답노트](../wrong-answers/README.md)

## 목차
1. [확장 가능하고 느슨하게 결합된 아키텍처](#loose-coupling)
2. [고가용성·내결함성 아키텍처](#high-availability)

---

<a id="loose-coupling"></a>
## 1. 확장 가능하고 느슨하게 결합된 아키텍처

> 시험 가이드 Task 2.1: Design scalable and loosely coupled architectures
> 다루는 회차: #6

**시험 가이드 키워드**: SQS(표준·FIFO, 가시성 타임아웃, DLQ), SNS 팬아웃, EventBridge, Step Functions, Lambda, API Gateway, 컨테이너(ECS·Fargate), 캐시, 마이크로서비스

**#6: 메시징으로 느슨하게 결합 (SQS·SNS·EventBridge·MQ)**
- 직접 호출하면 한쪽이 죽거나 느릴 때 같이 실패 → 가운데 '우체통'을 두면 보내는 쪽은 넣기만, 받는 쪽은 자기 속도로
- SQS = 큐, 1:1, 소비자가 꺼내 가는 pull. 처리 후 삭제. 보관 기본 4일·최대 14일. 관리형이라 여러 AZ에 중복 저장(큐가 죽어 유실될 걱정 X, 유실은 보관 기간 초과·계속 실패·리전 장애)
  - 가시성 제한 시간(기본 30초): 가져간 메시지를 처리 중 숨김. 처리 시간보다 짧으면 중복 처리 → 늘리기
  - Standard = 처리량 무제한, 최소 1회(중복 가능), 순서 X / FIFO = 순서 + 정확히 1회, 메시지 그룹 ID별 순서(그룹끼리는 병렬)
  - DLQ = 여러 번 실패한 메시지 격리. Long polling = 소비자가 묻고 큐가 최대 20초 기다렸다 답함 → 빈 응답·비용 감소. Delay queue = 넣은 직후 숨김
  - 단골: 웹 티어 → SQS → 워커 ASG, 확장 기준 = 인스턴스당 백로그(밀린 메시지 수)
- SNS = 토픽, 1:N push(SQS·Lambda·HTTP·이메일·SMS). 저장 안 함. 필터 정책
  - 팬아웃 = SNS → 서비스(종류)별 SQS 큐. 모두 받음 + 받는 쪽이 다운돼도 큐에 쌓여 유실 X. 같은 서비스의 서버 여러 대는 큐 하나 공유(작업 분산)
- EventBridge = 이벤트 버스 + 규칙(패턴 매칭). AWS 서비스 이벤트(EC2 상태 변경 등), SaaS 이벤트, 일정(cron), 아카이브·재생
- Amazon MQ = 기존 RabbitMQ·ActiveMQ(AMQP·MQTT) 그대로 관리형. SQS·SNS는 AWS 전용 API라 코드 수정

**#6: 서버리스 (Lambda·API Gateway·Step Functions·Fargate)**
- Lambda = 이벤트로 실행(S3, SQS, API Gateway, EventBridge 일정, DynamoDB Streams, Kinesis), 요청 수 + 실행 시간 과금, 최대 15분, 메모리 128MB~10GB(CPU 비례)
  - 동시성 = 리전 공용 풀(기본 1,000). 예약 동시성 = 이 함수 몫 확보 + 상한(다른 함수가 다 쓰는 것 방지, 하위 DB 연결 수 제한) / 프로비저닝된 동시성 = 미리 데움 → 콜드 스타트 제거
  - 기본: AWS 쪽 네트워크에서 실행(인터넷 O, 내 VPC 프라이빗 리소스 X). VPC 연결 = 내 서브넷에 ENI(사설 IP만) → RDS 접근 O, 인터넷은 NAT 필요. 파트너가 고정 IP만 허용 = VPC 연결 + NAT 게이트웨이의 탄력적 IP
  - 실행 환경마다 DB 연결을 따로 열어 폭주 → RDS Proxy
  - 15분 초과·컨테이너 = ECS Fargate(서버리스 컨테이너, 시간 제한 없음) / Batch. ECS = 컨테이너 관리자, 실행 유형 EC2(서버 내가) vs Fargate(서버 AWS)
- API Gateway = 서버리스 API의 정문(엔드포인트). 라우팅, 인증(Cognito 사용자 풀·Lambda 권한 부여자·IAM), 스로틀링, API 키 + 사용량 계획, 캐싱, 요청 검증, 스테이지. 비즈니스 로직은 Lambda에
  - REST API(기능 다, 비쌈) / HTTP API(싸고 단순, JWT) / WebSocket API(양방향 실시간)
  - ALB도 Lambda 대상 가능하지만 API 키·사용량 계획·WebSocket API 관리는 API Gateway만
- Cognito 사용자 풀 = 앱 회원 DB + 로그인 서버(가입·MFA·소셜 로그인) + JWT 발급 / 자격 증명 풀 = 로그인 사용자에게 임시 AWS 자격 증명(S3 직접 업로드)
- Step Functions = 여러 단계 순서·분기·병렬·재시도·보상(취소) 상태 머신. 사람 승인 = 콜백(작업 토큰), Standard 최대 1년 / Express 최대 5분 대량

| 키워드 | 정답 |
|---|---|
| 비동기 버퍼, 유실 방지, 워커 자기 속도 | SQS |
| 순서 + 정확히 1회 | SQS FIFO |
| 여러 시스템이 각자 받기 + 유실 X | SNS → SQS 팬아웃 |
| AWS 서비스 이벤트 반응, cron | EventBridge |
| 기존 RabbitMQ·ActiveMQ | Amazon MQ |
| 15분 초과 서버리스 | Fargate·Batch |
| 콜드 스타트 | 프로비저닝된 동시성 |
| API 키·호출 한도·WebSocket | API Gateway |
| 단계 조율·재시도·사람 승인 | Step Functions |

관련 오답: 없음

---

<a id="high-availability"></a>
## 2. 고가용성·내결함성 아키텍처

> 시험 가이드 Task 2.2: Design highly available and/or fault-tolerant architectures
> 다루는 회차: #3, #5, #7

**시험 가이드 키워드**: 다중 AZ, Auto Scaling, ELB 상태 확인, Route 53 장애 조치, RDS Multi-AZ, Aurora, DR 전략(백업·복원, 파일럿 라이트, 웜 스탠바이, 액티브-액티브), RPO·RTO

**#3: 컴퓨팅·트래픽 고가용성**
- AZ 장애 대비 + 자동 증감 = 2개 이상 AZ에 걸친 ASG + ALB
- ASG가 앱 오류 서버까지 교체하려면 ELB 상태 검사
- 리전 장애 대비 DNS 전환 = Route 53 장애 조치 라우팅(기본·보조 + 상태 검사). 빠른 전환이 필요하면 TTL 짧게

**#4: 스토리지 고가용성·DR**
- S3는 기본 3개 이상 AZ(One Zone-IA만 AZ 1개). 다른 리전 사본·DR = CRR(양쪽 버전 관리)
- EBS는 AZ 하나에 묶임 → AZ 장애 대비 = 스냅샷(다른 AZ에서 복원, 다른 리전으로 복사). 여러 AZ 공유 파일 = EFS

**#5: DB 고가용성·DR**
- HA(고가용성) = 한 리전 안 AZ 장애에도 계속 동작 / DR(재해 복구) = 리전 전체 장애에서 복구
- RDS Multi-AZ = HA용: 다른 AZ 대기, 동기 복제, 자동 장애 조치(같은 DNS 이름), 대기는 읽기 불가. 읽기 분산은 읽기 복제본
- RDS 리전 DR = 교차 리전 읽기 복제본 → 장애 시 수동 승격. 자동 백업 1~35일 + PITR, 수동 스냅샷은 다른 리전 복사 가능. 복원은 항상 새 인스턴스
- Aurora HA = 다른 AZ에 Aurora 복제본(자동 승격). 스토리지는 원래 3AZ×6사본
- Aurora Global Database = 리전 DR(RPO 약 1초, RTO 약 1분), 쓰기는 기본 리전 1곳 / DynamoDB Global Tables = 모든 리전 쓰기(멀티 액티브)
- DynamoDB·ElastiCache Redis도 Multi-AZ(Redis는 복제본 + 자동 장애 조치, Memcached는 없음)

**#7: DR 4가지 전략**
- RPO = 잃어도 되는 데이터(마지막 복구 시점 ~ 사고 사이 간격) / RTO = 멈춰 있어도 되는 시간. 짧을수록 더 자주 복사·더 많이 켜 둬야 해서 비쌈 (RPO는 보존 기간이 아니라 백업 간격)
- 백업 및 복원(수 시간, 최저가): 백업만 다른 리전에, 장애 시 IaC로 재구성
- 파일럿 라이트(수십 분): DB 등 핵심만 DR 리전에서 실행·복제, 앱 서버는 꺼짐(AMI) → 장애 시 승격 + 기동
- 웜 스탠바이(수 분): 전체를 축소 크기로 항상 실행 → 장애 시 확장만
- 다중 사이트 액티브-액티브(거의 0, 최고가): 여러 리전 실제 크기 동시 서비스
- 고르는 법: RTO·RPO를 만족하는 것 중 가장 싼 것
- 도구: Route 53 장애 조치 + 상태 확인, Aurora Global Database, RDS 교차 리전 복제본, DynamoDB Global Tables, S3 CRR, AWS Backup(중앙 정책, 교차 리전·계정 복사, Vault Lock = 루트도 삭제 불가), Elastic Disaster Recovery(DRS: 온프레미스·타 클라우드 서버를 블록 단위 지속 복제, RPO 초·RTO 분)

관련 오답: 없음

---
