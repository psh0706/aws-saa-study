# #3회차 실전문제: EC2 구매 옵션·Auto Scaling·ELB·Route 53

## EC2 구매 옵션

**P03-01.** 매일 밤 2시간 로그 분석 배치. 체크포인트로 중단돼도 이어서 처리 가능. 비용 최소? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. 온디맨드
- B. 스팟
- C. 3년 Standard RI
- D. 전용 호스트

<details><summary>정답</summary>

정답: B
해설: 중단 가능 + 최저 비용 = 스팟. 하루 2시간에 24시간 약정(RI)은 낭비.
</details>

**P03-02.** 1년 이상 상시 EC2 10대 + 연말 2주 추가 10대, 중단 불가. 가장 비용 효율적인 방법? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. 20대 온디맨드
- B. 20대 스팟
- C. 20대 1년 RI
- D. 상시 10대 SP/RI + 연말 10대 온디맨드

<details><summary>정답</summary>

정답: D
해설: 기본 부하 = 약정, 급증분 = 온디맨드(중단 불가라 스팟 X).
</details>

**P03-03.** 다음 달 2주간 특정 AZ에서 용량 부족이 절대 없어야 하고 장기 약정은 원치 않는다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. 온디맨드 용량 예약
- B. 스팟 미리 요청
- C. 1년 Convertible RI
- D. 전용 인스턴스

<details><summary>정답</summary>

정답: A
해설: 특정 AZ 용량 보장 + 약정 없음 = 용량 예약(할인 없음).
</details>

## Auto Scaling

**P03-04.** 매주 월 9시 출근 러시. CPU 정책으론 처음 10~15분 느림. 패턴은 매주 같다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-compute)
- A. 대상 추적 목표 70%로
- B. 단계 조정 90%에 +4
- C. 월 08:30 예약 조정
- D. 인스턴스 유형 확대

<details><summary>정답</summary>

정답: C
해설: 정해진 시간 패턴 = 예약 조정(또는 예측 조정)으로 미리 늘림.
</details>

**P03-05.** 한 AZ에 EC2 2대. AZ 장애에도 유지 + 트래픽 따라 자동 증감. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 같은 AZ에서 max 증가
- B. 2개 이상 AZ ASG + ALB
- C. 스케일 업
- D. 다른 리전 수동 백업

<details><summary>정답</summary>

정답: B
해설: 다중 AZ ASG + ALB = 고가용성 + 탄력성.
</details>

**P03-06.** 초기화 10분 걸려 스케일 아웃이 느림. 초기화된 인스턴스를 대기시켜 빠르게 투입하려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-compute)
- A. 쿨다운 감소
- B. 시작 수명 주기 후크
- C. 스팟 혼합
- D. 웜 풀

<details><summary>정답</summary>

정답: D
해설: 미리 초기화된 대기실 = 웜 풀.
</details>

## ELB (ALB·NLB·GWLB)

**P03-07.** 세션을 서버 메모리에 저장, 서버 4대로 늘리자 가끔 로그아웃. 코드 변경 없이 빠르게? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. NLB로 교체
- B. ALB 고정 세션(sticky)
- C. 교차 영역 끄기
- D. 인스턴스 확대

<details><summary>정답</summary>

정답: B
해설: 쿠키(HTTP 헤더)로 같은 서버 고정 = ALB 고정 세션. 근본 해결은 ElastiCache·DynamoDB 세션 저장.
</details>

**P03-08.** UDP 게임 서버, 초저지연, 초당 수백만 요청. → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. ALB
- B. CloudFront
- C. NLB
- D. GWLB

<details><summary>정답</summary>

정답: C
해설: UDP·초저지연·수백만 = NLB. ALB는 HTTP 전용.
</details>

**P03-09.** 스케일 인·배포로 서버 교체 시 오래 걸리는 요청이 끊긴다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 등록 취소 지연(연결 드레이닝)
- B. 고정 세션
- C. 교차 영역 켜기
- D. 상태 검사 간격 축소

<details><summary>정답</summary>

정답: A
해설: 빠질 서버는 새 요청 차단, 진행 중 요청은 끝까지 처리.
</details>

## Route 53

**P03-10.** EU 사용자는 법규상 프랑크푸르트에서만 처리, 나머지는 서울. → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 지리 위치(EU→프랑크푸르트, 기본→서울)
- B. 지연 시간
- C. 가중치 50:50
- D. 다중 값 응답

<details><summary>정답</summary>

정답: A
해설: 위치·규정 = 지리 위치(기본 레코드 필요). 지연 시간은 EU도 서울로 갈 수 있음.
</details>

**P03-11.** 규제 없음, 3개 리전 중 응답이 가장 빠른 곳으로 연결. → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 지리 위치
- B. 장애 조치
- C. 단순
- D. 지연 시간

<details><summary>정답</summary>

정답: D
해설: 가장 빠른 = 지연 시간.
</details>

**P03-12.** ELB 없이 DNS가 정상 서버 IP 여러 개만 돌려주고 고장 난 IP는 자동 제외. → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 단순 레코드에 IP 4개
- B. 상태 검사 + 다중 값 응답
- C. 상태 검사 없는 가중치 25%씩
- D. 지리 근접

<details><summary>정답</summary>

정답: B
해설: 정상 IP 최대 8개 = 다중 값 응답. 단순은 상태 검사 불가.
</details>
