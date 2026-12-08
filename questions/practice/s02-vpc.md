# #2회차 실전문제: VPC 설계

**P02-01.** ALB·앱 서버·EC2 DB 구성. DB는 인터넷에서 직접 접근 불가, OS 패치는 다운로드해야 한다. 구성은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. DB 퍼블릭 + 퍼블릭 IP
- B. DB 프라이빗 + 그 서브넷에 IGW 경로
- C. DB 프라이빗 + NAT도 같은 프라이빗 서브넷
- D. DB 프라이빗 + 퍼블릭 서브넷의 NAT로 0.0.0.0/0

<details><summary>정답</summary>

정답: D
해설: NAT는 퍼블릭 서브넷에 있어야 IGW로 나갈 수 있다.
</details>

**P02-02.** NAT가 AZ-a에만 있어 AZ-a 장애 때 AZ-b도 인터넷이 끊긴다. 해결은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. NAT 크기 증가
- B. AZ-b에도 NAT + 각 AZ 라우팅 테이블이 자기 AZ NAT를 가리킴
- C. IGW 추가
- D. 인스턴스를 AZ-a로

<details><summary>정답</summary>

정답: B
해설: NAT는 AZ 단위 리소스.
</details>

**P02-03.** 퍼블릭 서브넷 EC2, IGW 경로·SG·NACL 모두 허용인데 인터넷 접속 불가. 원인은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. NAT 없음
- B. CIDR 작음
- C. 퍼블릭 IP·Elastic IP 없음
- D. 서브넷이 두 AZ에 걸침

<details><summary>정답</summary>

정답: C
해설: 인터넷 3조건: IGW 경로 + 퍼블릭 IP + 보안 허용.
</details>

**P02-04.** Auto Scaling 앱 서버만 DB 3306 접근. 운영 부담 최소? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. DB SG 인바운드 3306, 소스 = 앱 서버 SG
- B. IP 나열 + Lambda 갱신
- C. NACL 0.0.0.0/0 3306 허용
- D. DB를 앱 서버에 설치

<details><summary>정답</summary>

정답: A
해설: SG 참조는 새 인스턴스도 자동 포함.
</details>

**P02-05.** 새 NACL: 인바운드 443, 아웃바운드 443만 허용. SG는 인바운드 443 허용. 접속 타임아웃. 해결은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. SG 아웃바운드 1024-65535
- B. NACL 인바운드 80
- C. IGW 재연결
- D. NACL 아웃바운드 임시 포트 1024-65535 허용

<details><summary>정답</summary>

정답: D
해설: NACL은 stateless라 응답(클라이언트 임시 포트) 허용이 따로 필요.
</details>

**P02-06.** NACL 100번 = 0.0.0.0/0의 80 허용, 200번 = 203.0.113.5 거부. 공격이 계속 들어온다. 해결은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. SG에 거부 규칙
- B. 200을 300으로
- C. 거부 규칙을 100보다 낮은 번호(90)로
- D. 아웃바운드에도 200번 거부

<details><summary>정답</summary>

정답: C
해설: 낮은 번호부터 처음 일치 규칙에서 결정.
</details>

**P02-07.** 프라이빗 EC2들이 매일 수 TB를 같은 리전 S3에 올린다. NAT 처리 비용이 크고 트래픽이 인터넷으로 나가지 않아야 한다. 가장 비용 효율적인 방법은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. AZ마다 NAT 추가
- B. S3 게이트웨이 엔드포인트를 만들어 프라이빗 라우팅 테이블에 연결
- C. EC2를 퍼블릭으로
- D. Direct Connect

<details><summary>정답</summary>

정답: B
해설: 게이트웨이 엔드포인트는 무료, NAT를 안 거침.
</details>

**P02-08.** 한 리전에 VPC 30개가 서로 다 통신하고 온프레미스와도 연결. 관리 최소? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. 모든 쌍 피어링
- B. VPC마다 VPN
- C. 모든 VPC에 게이트웨이 엔드포인트
- D. Transit Gateway에 VPC와 온프레미스 VPN 연결

<details><summary>정답</summary>

정답: D
해설: 허브 앤 스포크, 전이적 라우팅.
</details>

**P02-09.** 2주 뒤부터 온프레미스와 VPC 사이 암호화 통신, 저예산, 트래픽 적음. 방법은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-network)
- A. Site-to-Site VPN
- B. Direct Connect
- C. VPC 피어링
- D. 퍼블릭 IP + 보안 그룹

<details><summary>정답</summary>

정답: A
해설: 빨리 + 싸게 + 암호화 = VPN.
</details>

