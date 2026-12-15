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

(회차 수업 뒤에 내 말로 정리)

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

관련 오답: 없음

---
