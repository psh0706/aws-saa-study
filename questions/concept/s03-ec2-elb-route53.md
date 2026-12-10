# #3회차 개념확인문제: EC2 구매 옵션·Auto Scaling·ELB·Route 53

## 시작 복습 (#1 IAM·#2 VPC 약점)

**R03-01.** 계정 B의 역할이 계정 A의 S3 버킷을 읽게 할 때, 버킷 쪽에 붙여 `Principal`을 적는 정책은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. SCP
- B. IAM 자격 증명 기반 정책
- C. S3 버킷 정책(리소스 기반)
- D. 권한 경계

<details><summary>정답</summary>

정답: C
해설: Principal = 리소스 기반 정책. 교차 계정은 B의 자격 증명 정책 + A의 버킷 정책 양쪽 허용.
</details>

**R03-02.** 리드에게 역할 생성을 위임하되 만든 역할은 상한을 넘지 못하고, 같은 계정 다른 팀엔 영향 없어야 한다. → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 리드가 만드는 역할에 권한 경계를 강제
- B. OU에 SCP를 붙여 IAM 작업 제한
- C. AdministratorAccess + CloudTrail 감시
- D. 루트 자격 증명 공유

<details><summary>정답</summary>

정답: A
해설: SCP는 계정·OU 전체(모든 사용자·역할)에 걸려 다른 팀까지 막힘. 사람·역할 단위 상한 = 권한 경계.
</details>

**R03-03.** 모든 계정에서 퍼블릭 S3 버킷을 막지 말고 탐지·미준수 표시·알림만 하려면? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. SCP
- B. IAM 정책
- C. 권한 경계
- D. AWS Config 규칙

<details><summary>정답</summary>

정답: D
해설: 탐지형 = Config. SCP·IAM·경계는 예방형(거부).
</details>

**R03-04.** 모바일 앱 고객 수십만 명이 구글 로그인 후 S3에 직접 업로드하려면? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. Organizations
- B. IAM Identity Center
- C. Amazon Cognito
- D. 고객마다 IAM 사용자

<details><summary>정답</summary>

정답: C
해설: 앱 고객 = Cognito, 직원 + 여러 계정 = Identity Center.
</details>

**R03-05.** 프라이빗 EC2가 NAT를 통해 외부 결제 API(443)를 호출한다. 보안 그룹에 꼭 필요한 규칙은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 인바운드 443, 소스 0.0.0.0/0
- B. 아웃바운드 443, 대상 0.0.0.0/0
- C. 인바운드 1024-65535
- D. 인바운드 443 + 아웃바운드 1024-65535

<details><summary>정답</summary>

정답: B
해설: 내가 먼저 걸면 아웃바운드, 포트는 받는 쪽 문 번호(443). SG는 stateful이라 응답은 자동. 임시 포트 규칙은 NACL용.
</details>

## EC2 구매 옵션

**C03-01.** 2분 경고 후 회수될 수 있는 대신 최대 약 90% 할인되는 구매 옵션은? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. 온디맨드
- B. Standard RI
- C. 전용 호스트
- D. 스팟

<details><summary>정답</summary>

정답: D
해설: 스팟 = 남는 용량, 중단 가능 작업용.
</details>

**C03-02.** 소켓·코어 기준 라이선스(BYOL)를 쓰려고 물리 서버를 보고 배치를 제어해야 한다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. 전용 호스트
- B. 전용 인스턴스
- C. 스팟
- D. Compute Savings Plans

<details><summary>정답</summary>

정답: A
해설: 가시성·제어 = 전용 호스트. 전용 인스턴스는 하드웨어 분리만.
</details>

**C03-03.** 1년 약정 할인을 받되 패밀리·리전이 바뀌고 Lambda·Fargate로 옮겨도 계속 적용되려면? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-compute)
- A. Standard RI
- B. EC2 Instance Savings Plans
- C. Compute Savings Plans
- D. 온디맨드 용량 예약

<details><summary>정답</summary>

정답: C
해설: Compute SP = 가장 유연(패밀리·리전·OS 무관, Lambda·Fargate 포함).
</details>

## Auto Scaling

**C03-04.** ASG 평균 CPU를 50% 근처로 유지, 목표값만 정하면 되는 가장 간단한 정책은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-compute)
- A. 단순 조정
- B. 대상 추적 조정
- C. 예약 조정
- D. 단계 조정

<details><summary>정답</summary>

정답: B
해설: '○○% 유지' = 대상 추적. 단순·단계는 알람·조정량을 직접 설계(이름 함정).
</details>

**C03-05.** EC2는 running인데 앱이 500 에러, ALB는 트래픽을 끊었지만 ASG가 교체하지 않는다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-compute)
- A. 최대 용량 증가
- B. 예약 조정 추가
- C. 인스턴스 유형 확대
- D. ASG 상태 검사에 ELB 상태 검사 추가

<details><summary>정답</summary>

정답: D
해설: 기본 EC2 상태 검사는 서버만 봄. ELB 상태 검사 = 앱 비정상도 교체.
</details>

**C03-06.** 스케일 인으로 종료되기 직전 로그를 S3로 복사할 시간이 필요하다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-compute)
- A. 수명 주기 후크
- B. 종료 정책 OldestInstance
- C. 쿨다운 증가
- D. 웜 풀

<details><summary>정답</summary>

정답: A
해설: 종료 전 대기 상태에서 작업 = 수명 주기 후크.
</details>

## ELB (ALB·NLB·GWLB)

**C03-07.** /api는 API 서버 그룹, /images는 이미지 서버 그룹으로 보내려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. NLB
- B. GWLB
- C. ALB
- D. CLB

<details><summary>정답</summary>

정답: C
해설: 경로·호스트 기반 = L7 ALB.
</details>

**C03-08.** 고객사 방화벽에 등록할, AZ마다 바뀌지 않는 고정 IP(EIP)가 필요하다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. NLB
- B. ALB
- C. GWLB
- D. ALB + 보안 그룹

<details><summary>정답</summary>

정답: A
해설: NLB = AZ별 고정 IP·EIP. ALB IP는 바뀜.
</details>

**C03-09.** 모든 트래픽을 서드파티 방화벽 가상 어플라이언스 여러 대에 통과시켜 검사하고 확장하려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. ALB
- B. NLB
- C. CloudFront
- D. GWLB

<details><summary>정답</summary>

정답: D
해설: 서드파티 어플라이언스 = GWLB(라우팅 테이블이 GWLB 엔드포인트로 끌어다 투명하게 통과).
</details>

## Route 53

**C03-10.** 루트 도메인 shop.co.kr 자체를 ALB DNS 이름에 연결하는 레코드는? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. CNAME
- B. 별칭(Alias)
- C. MX
- D. ALB 현재 IP의 AAAA

<details><summary>정답</summary>

정답: B
해설: CNAME은 루트 도메인 불가. AWS 리소스·루트 = Alias(조회 무료).
</details>

**C03-11.** 새 버전에 10%, 기존 버전에 90%를 보내 시험하려면? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 지연 시간
- B. 장애 조치
- C. 지리 위치
- D. 가중치

<details><summary>정답</summary>

정답: D
해설: 비율 분할(카나리·A/B) = 가중치.
</details>

**C03-12.** 평소 서울 ALB, 상태 검사 실패 시 다른 리전 S3 점검 페이지로 자동 전환. → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 가중치
- B. 단순
- C. 장애 조치
- D. 다중 값 응답

<details><summary>정답</summary>

정답: C
해설: 기본·보조 + 상태 검사 = 장애 조치(액티브-패시브).
</details>
