# #4회차 개념확인문제: S3·EBS·EFS·FSx·하이브리드 스토리지

## 시작 복습 (#1~#3 약점 3패턴)

**R04-01.** 계정 B의 IAM 역할이 계정 A의 S3 버킷에서 객체를 읽어야 한다. `"Principal": "arn:aws:iam::B계정:role/Reader"`를 적어야 하는 곳은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 계정 B의 Reader 역할에 붙인 자격 증명 기반 정책
- B. 계정 A가 속한 OU에 붙인 SCP
- C. Reader 역할에 설정한 권한 경계
- D. 계정 A의 S3 버킷에 붙인 버킷 정책

<details><summary>정답</summary>

정답: D
해설: Principal('누가 들어올 수 있나')은 리소스 기반 정책에만. 자격 증명 정책·SCP·권한 경계는 붙은 대상이 곧 적용 대상이라 Principal이 없음.
</details>

**R04-02.** 신입 개발자에게 IAM 역할 생성 권한을 주되, 신입이 만든 역할은 S3·DynamoDB를 넘는 권한을 못 갖고 같은 계정의 다른 팀원에겐 영향이 없어야 한다. → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 이 계정이 속한 OU에 S3·DynamoDB만 허용하는 SCP를 붙인다
- B. 권한 경계를 만들고, 신입이 역할을 생성할 때 그 경계를 반드시 붙이도록 조건으로 강제한다
- C. AWS Config 규칙으로 S3·DynamoDB 외 권한을 가진 역할을 탐지한다
- D. 루트 사용자에 MFA를 설정하고 신입에게 AdministratorAccess를 준다

<details><summary>정답</summary>

정답: B
해설: SCP는 계정·OU 전체에 걸려 다른 팀원까지 막힘. 한 사람·역할 단위 상한 = 권한 경계. Config는 탐지만.
</details>

**R04-03.** 프라이빗 서브넷 EC2가 NAT 게이트웨이를 거쳐 외부 결제 API(HTTPS)를 호출한다. EC2 보안 그룹에 꼭 필요한 규칙은? → [개념](../../notes/domain1-secure-architectures.md#secure-workloads)
- A. 인바운드 TCP 443 허용
- B. 인바운드 TCP 443 허용 + 아웃바운드 TCP 1024-65535 허용
- C. 아웃바운드 TCP 443 허용
- D. 인바운드 TCP 1024-65535 허용

<details><summary>정답</summary>

정답: C
해설: 이 서버가 먼저 걸면 아웃바운드, 포트는 받는 쪽(API 서버) 443. SG는 stateful이라 응답 자동 허용.
</details>

## ① S3 스토리지 클래스·수명 주기

**C04-01.** 새 서비스의 로그 데이터. 얼마나 자주 읽힐지 예측할 수 없고, 검색 요금 걱정 없이 비용을 자동 최적화하고 싶다. → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. S3 Standard-IA
- B. S3 Intelligent-Tiering
- C. S3 One Zone-IA
- D. S3 Glacier Flexible Retrieval

<details><summary>정답</summary>

정답: B
해설: 접근 패턴 모름 = Intelligent-Tiering(클래스 안의 가격 계층을 자동 조정, 검색 요금 없음, 소액 모니터링 요금). IA는 꺼낼 때 검색 요금.
</details>

**C04-02.** 데이터를 AZ 하나에만 저장해서 그 AZ가 파괴되면 데이터를 잃을 수 있는 클래스는? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. S3 Standard
- B. S3 Standard-IA
- C. S3 Glacier Instant Retrieval
- D. S3 One Zone-IA

<details><summary>정답</summary>

정답: D
해설: One Zone-IA만 AZ 1개. 나머지는 3개 이상 AZ.
</details>

**C04-03.** S3 수명 주기 규칙으로 할 수 없는 것은? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. 객체가 다시 읽히면 자동으로 Standard 클래스로 되돌리기
- B. 업로드 30일 후 Standard-IA로 전환하기
- C. 업로드 365일 후 객체를 삭제하기
- D. 완료되지 않은 멀티파트 업로드를 7일 후 정리하기

<details><summary>정답</summary>

정답: A
해설: 수명 주기 = 날짜 기준 한 방향(전환·만료). 읽힘을 감지해 올리는 건 Intelligent-Tiering.
</details>

## ② S3 버전 관리·복제·암호화·presigned URL

**C04-04.** S3 교차 리전 복제(CRR)를 설정하기 위해 반드시 필요한 조건은? → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 원본과 대상 버킷이 같은 AWS 계정에 있어야 한다
- B. 대상 버킷의 기본 스토리지 클래스가 Glacier여야 한다
- C. 원본과 대상 버킷 모두 버전 관리가 활성화되어 있어야 한다
- D. 두 버킷 모두 퍼블릭 액세스 차단을 해제해야 한다

<details><summary>정답</summary>

정답: C
해설: 복제는 양쪽 버전 관리가 필수. 다른 계정도 가능, 대상 클래스는 자유, 퍼블릭과 무관.
</details>

**C04-05.** 암호화 키를 누가 언제 썼는지 CloudTrail로 감사하고, 키 정책으로 키 사용 권한을 통제하고 싶다. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. SSE-KMS
- B. SSE-S3
- C. SSE-C
- D. S3 Transfer Acceleration

<details><summary>정답</summary>

정답: A
해설: 키 사용 감사·키 정책 = SSE-KMS. SSE-S3는 AWS가 전부 관리, SSE-C는 고객이 키를 보냄, Transfer Acceleration은 업로드 가속.
</details>

**C04-06.** S3 presigned URL에 대한 설명으로 옳은 것은? → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 한 번 만들면 영구적으로 유효하다
- B. URL을 받은 사람의 IAM 권한으로 동작한다
- C. 버킷을 퍼블릭으로 열어야만 사용할 수 있다
- D. URL을 만든 주체의 권한으로 서명되며 만료 시간이 있다

<details><summary>정답</summary>

정답: D
해설: 만든 사람 권한으로 서명, 만료(최대 7일). 받는 사람은 AWS 계정 불필요, 버킷은 비공개 그대로.
</details>

## ③ EBS·인스턴스 스토어·EFS·FSx

**C04-07.** EC2를 중지했다가 다시 시작하면 데이터가 사라지는 스토리지는? → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. EBS gp3 볼륨
- B. Amazon EFS 파일 시스템
- C. EBS 스냅샷
- D. 인스턴스 스토어 볼륨

<details><summary>정답</summary>

정답: D
해설: 인스턴스 스토어 = 호스트에 붙은 휘발성 디스크. 중지·종료·하드웨어 장애 시 소멸.
</details>

**C04-08.** 여러 AZ의 Linux EC2들이 같은 파일 시스템을 동시에 마운트해 읽고 쓰고, 용량은 자동으로 커져야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. EBS gp3 볼륨
- B. Amazon EFS
- C. 인스턴스 스토어
- D. Amazon FSx for Windows File Server

<details><summary>정답</summary>

정답: B
해설: Linux + 다중 AZ 공유 + 자동 확장 = EFS(NFS). FSx for Windows는 SMB.
</details>

**C04-09.** Windows 사내 앱이 SMB 공유 폴더가 필요하고 기존 Active Directory 계정으로 권한을 관리해야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. Amazon FSx for Windows File Server
- B. Amazon EFS
- C. Amazon FSx for Lustre
- D. Amazon S3 Standard

<details><summary>정답</summary>

정답: A
해설: Windows·SMB·AD = FSx for Windows. EFS·Lustre는 Linux.
</details>

## ④ Storage Gateway·DataSync·Transfer Family

**C04-10.** 기존 백업 소프트웨어로 물리 테이프에 백업 중. 백업 절차는 그대로 두고 테이프만 클라우드로 바꾸고 싶다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. S3 File Gateway
- B. Volume Gateway (캐시 모드)
- C. Tape Gateway
- D. AWS DataSync

<details><summary>정답</summary>

정답: C
해설: 가상 테이프 라이브러리(VTL) = Tape Gateway. 가상 테이프는 S3 → Glacier·Deep Archive.
</details>

**C04-11.** 온프레미스 앱이 iSCSI 볼륨의 전체 데이터에 낮은 지연으로 접근해야 하고, 데이터는 AWS에 비동기로 백업되어야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. Volume Gateway 저장(Stored) 모드
- B. Volume Gateway 캐시(Cached) 모드
- C. S3 File Gateway
- D. Tape Gateway

<details><summary>정답</summary>

정답: A
해설: iSCSI = Volume Gateway. 전체 데이터 로컬 + AWS에 EBS 스냅샷 백업 = 저장 모드. 캐시 모드는 원본이 S3, 로컬은 자주 쓰는 것만. S3 File Gateway는 NFS/SMB.
</details>

**C04-12.** 온프레미스 NAS의 파일 30TB를 네트워크로 S3에 이전하고, 암호화와 무결성 검증이 자동으로 되길 원한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. Tape Gateway
- B. AWS DataSync
- C. AWS Transfer Family
- D. Volume Gateway

<details><summary>정답</summary>

정답: B
해설: 온라인 대량 이전·주기 동기화 = DataSync. Transfer Family는 SFTP 입구, 게이트웨이는 계속 연결해 쓰는 용도.
</details>
