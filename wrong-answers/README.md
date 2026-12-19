# 오답노트

틀린 문제 1개 = 파일 1개. [`templates/wrong-answer.md`](../templates/wrong-answer.md)를 복사해서 씁니다.

- 파일 이름: `YYYY-MM-DD-d<도메인>-<키워드>.md` (예: `2026-12-08-d1-sg-vs-nacl.md`)
- 각 오답 파일 맨 아래 **📖 개념 다시 보기** 링크로 [notes](../notes/)의 해당 섹션에 가고, notes 각 섹션 끝 **관련 오답**에서 다시 이리로 옵니다.
- 시험 전날에는 이 목록에서 "다시 맞힘" ☐인 것부터 복습합니다.

## 목록

| 날짜 | 도메인 | 주제 | 파일 | 개념 | 다시 맞힘 |
|---|---|---|---|---|---|
| 12/08 | 1 | Principal은 리소스 기반 정책에만 | [2026-12-08-d1-principal-resource-policy.md](2026-12-08-d1-principal-resource-policy.md) (12/10 다시 틀림) | [secure-access](../notes/domain1-secure-architectures.md#secure-access) | ☑ 1회 (12/12) |
| 12/08 | 1 | 권한 위임 + 권한 상승 방지 = 권한 경계 | [2026-12-08-d1-permission-boundary-delegation.md](2026-12-08-d1-permission-boundary-delegation.md) (12/10 다시 틀림) | [secure-access](../notes/domain1-secure-architectures.md#secure-access) | ☑ 1회 (12/12) |
| 12/08 | 1 | 직원 + 여러 계정 = Identity Center, 앱 고객 = Cognito | [2026-12-08-d1-identity-center-vs-cognito.md](2026-12-08-d1-identity-center-vs-cognito.md) | [secure-access](../notes/domain1-secure-architectures.md#secure-access) | ☐ |
| 12/08 | 1 | SCP는 관리 계정만 예외, 멤버 루트도 막는다 | [2026-12-08-d1-scp-management-account.md](2026-12-08-d1-scp-management-account.md) | [secure-access](../notes/domain1-secure-architectures.md#secure-access) | ☐ |
| 12/08 | 1 | Control Tower 가드레일: 예방 = SCP, 탐지 = Config | [2026-12-08-d1-control-tower-detective-config.md](2026-12-08-d1-control-tower-detective-config.md) | [secure-access](../notes/domain1-secure-architectures.md#secure-access) | ☐ |
| 12/08 | 1 | NAT 게이트웨이는 퍼블릭 서브넷에 | [2026-12-08-d1-nat-in-public-subnet.md](2026-12-08-d1-nat-in-public-subnet.md) | [secure-workloads](../notes/domain1-secure-architectures.md#secure-workloads) | ☐ |
| 12/10 | 1 | 내가 걸면 아웃바운드: EC2 → 외부 API 443 | [2026-12-10-d1-sg-outbound-direction.md](2026-12-10-d1-sg-outbound-direction.md) (12/16 다시 틀림) | [secure-workloads](../notes/domain1-secure-architectures.md#secure-workloads) | ☑ 2회 (12/16) |
| 12/10 | 3 | CPU ○○% 유지 = 대상 추적 (단순 조정 아님) | [2026-12-10-d3-target-tracking-vs-simple.md](2026-12-10-d3-target-tracking-vs-simple.md) | [hp-compute](../notes/domain3-high-performing-architectures.md#hp-compute) | ☐ |
| 12/12 | 3 | EBS를 다른 AZ로 = 스냅샷 (Multi-Attach는 같은 AZ만) | [2026-12-12-d3-ebs-multi-attach-same-az.md](2026-12-12-d3-ebs-multi-attach-same-az.md) (12/14 다시 틀림) | [hp-storage](../notes/domain3-high-performing-architectures.md#hp-storage) | ☑ 1회 (12/16) |
| 12/12 | 3 | iSCSI = Volume Gateway, 전체 로컬 = 저장 모드 | [2026-12-12-d3-volume-gateway-iscsi.md](2026-12-12-d3-volume-gateway-iscsi.md) (12/14 다시 틀림) | [hp-storage](../notes/domain3-high-performing-architectures.md#hp-storage) | ☑ 1회 (12/16) |
| 12/12 | 3 | 매일 반복 동기화 = DataSync (Snowball은 일회성 오프라인) | [2026-12-12-d3-datasync-vs-snowball.md](2026-12-12-d3-datasync-vs-snowball.md) | [hp-storage](../notes/domain3-high-performing-architectures.md#hp-storage) | ☑ 1회 (12/14) |
| 12/16 | 3 | Aurora 읽기 분산 = 리더 엔드포인트 (클러스터 엔드포인트는 Writer) | [2026-12-16-d3-aurora-reader-endpoint.md](2026-12-16-d3-aurora-reader-endpoint.md) | [hp-database](../notes/domain3-high-performing-architectures.md#hp-database) | ☑ 2회 (12/16) |
| 12/16 | 3 | 스키마 유연 + 초당 대량 쓰기 = DynamoDB (Aurora Serverless 아님) | [2026-12-16-d3-dynamodb-vs-aurora-serverless.md](2026-12-16-d3-dynamodb-vs-aurora-serverless.md) | [hp-database](../notes/domain3-high-performing-architectures.md#hp-database) | ☑ 1회 (12/16) |
| 12/16 | 3 | 밀리초 순위·집계 = ElastiCache Redis (Firehose·Athena 아님) | [2026-12-16-d3-realtime-ranking-redis-vs-athena.md](2026-12-16-d3-realtime-ranking-redis-vs-athena.md) (12/17, 12/19 다시 틀림) | [hp-database](../notes/domain3-high-performing-architectures.md#hp-database) | ☑ 1회 (12/19) ⭐ 시험 전 복습 1순위 |
| 12/17 | 1 | 게이트웨이 엔드포인트는 S3·DynamoDB만, 나머지는 인터페이스 | [2026-12-17-d1-interface-vs-gateway-endpoint.md](2026-12-17-d1-interface-vs-gateway-endpoint.md) | [secure-workloads](../notes/domain1-secure-architectures.md#secure-workloads) | ☑ 1회 (12/17) |
| 12/17 | 1 | AWS 서비스 간 권한 = IAM 역할 (액세스 키는 어디에 둬도 오답) | [2026-12-17-d1-lambda-execution-role.md](2026-12-17-d1-lambda-execution-role.md) | [secure-access](../notes/domain1-secure-architectures.md#secure-access) | ☑ 1회 (12/19) |
| 12/17 | 3 | 순서 + 여러 소비자 + 재처리 = Kinesis Data Streams (SQS FIFO 아님) | [2026-12-17-d3-kinesis-vs-sqs-fifo-replay.md](2026-12-17-d3-kinesis-vs-sqs-fifo-replay.md) (12/19 다시 틀림) | [hp-ingestion](../notes/domain3-high-performing-architectures.md#hp-ingestion) | ☑ 1회 (12/19) |

## 도메인별 오답 수

| 도메인 1 | 도메인 2 | 도메인 3 | 도메인 4 |
|---|---|---|---|
| 9 | 0 | 8 | 0 |
