# #2회차 개념확인문제: VPC 설계

**C02-01.** 서브넷을 퍼블릭으로 만드는 것은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 이름에 public
- B. NAT 게이트웨이 연결
- C. 라우팅 테이블에 0.0.0.0/0 → IGW 경로
- D. CIDR이 /24보다 큼

<details><summary>정답</summary>

정답: C
해설: 퍼블릭/프라이빗 차이는 라우팅 테이블.
</details>

**C02-02.** 서브넷과 AZ의 관계는? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 여러 AZ에 걸침
- B. AZ 하나에만 속함
- C. 리전 전체
- D. 엣지 로케이션

<details><summary>정답</summary>

정답: B
해설: 서브넷 1개 → AZ 1개. HA = AZ마다 서브넷.
</details>

**C02-03.** NAT 게이트웨이 설명으로 맞는 것은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 퍼블릭 서브넷에 두고, 프라이빗 인스턴스가 나가는 연결만 허용
- B. 프라이빗 서브넷에 두고 들어오는 연결 허용
- C. VPC 두 개 연결
- D. 리전에 하나면 모든 AZ 자동 이중화

<details><summary>정답</summary>

정답: A
해설: NAT는 AZ 하나에 속함. AZ마다 하나씩.
</details>

**C02-04.** 보안 그룹이 stateful이라는 뜻은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 번호 순서 평가
- B. 허용·거부 모두
- C. 서브넷 전체 적용
- D. 허용된 인바운드 요청의 응답은 아웃바운드 규칙과 상관없이 나간다

<details><summary>정답</summary>

정답: D
해설: A·B·C는 NACL 특징.
</details>

**C02-05.** 특정 IP를 명시적으로 차단할 수 있는 것은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 보안 그룹 거부 규칙
- B. NACL 거부 규칙
- C. local 경로
- D. NAT 게이트웨이

<details><summary>정답</summary>

정답: B
해설: SG는 허용만(화이트리스트).
</details>

**C02-06.** NACL 규칙은 어떻게 평가되나? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 전부 보고 하나라도 허용이면 통과
- B. 거부 먼저
- C. 낮은 번호부터, 처음 일치하는 규칙 적용
- D. 최근 추가 규칙

<details><summary>정답</summary>

정답: C
해설: if / else if 체인. A는 SG 방식.
</details>

**C02-07.** S3·DynamoDB만 지원하고 라우팅 테이블에 경로로 추가되는 것은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 인터페이스 엔드포인트
- B. NAT 게이트웨이
- C. 게이트웨이 엔드포인트
- D. VPC 피어링

<details><summary>정답</summary>

정답: C
해설: 게이트웨이 엔드포인트 = 라우팅 경로, 무료. 인터페이스 엔드포인트 = 서브넷의 ENI, 유료.
</details>

**C02-08.** VPC 피어링 설명으로 맞는 것은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. A↔B, B↔C를 피어링해도 A와 C는 통신할 수 없다
- B. CIDR이 겹쳐도 연결된다
- C. 같은 리전끼리만
- D. 한 피어링으로 수십 개 VPC 연결

<details><summary>정답</summary>

정답: A
해설: 전이적 라우팅 불가, CIDR 겹침 불가, 다른 리전·계정 가능.
</details>

**C02-09.** Direct Connect의 특징은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 인터넷 위 IPsec, 몇 분 만에 구성
- B. 기본 암호화
- C. VPC 수십 개 허브
- D. 전용 물리 회선, 일정한 성능, 구축에 오래 걸림

<details><summary>정답</summary>

정답: D
해설: DX는 기본 암호화가 아님(VPN over DX 또는 MACsec).
</details>

