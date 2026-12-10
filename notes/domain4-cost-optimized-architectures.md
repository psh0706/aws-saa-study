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

(회차 수업 뒤에 내 말로 정리)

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

관련 오답: 없음

---

<a id="cost-database"></a>
## 3. 비용 최적화 데이터베이스

> 시험 가이드 Task 4.3: Design cost-optimized database solutions
> 다루는 회차: #5, #7

**시험 가이드 키워드**: DynamoDB 용량 모드, Aurora Serverless, RDS 예약 인스턴스, 캐시로 읽기 비용 줄이기, 백업 보존

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

---

<a id="cost-network"></a>
## 4. 비용 최적화 네트워크

> 시험 가이드 Task 4.4: Design cost-optimized network architectures
> 다루는 회차: #2, #7

**시험 가이드 키워드**: 데이터 전송 요금, NAT 게이트웨이 비용, VPC 게이트웨이 엔드포인트(S3·DynamoDB), CloudFront로 송신 비용 절감, Direct Connect vs VPN

(회차 수업 뒤에 내 말로 정리)

관련 오답: 없음

---
