# 도메인 1: 보안 아키텍처 설계 (30%)

"누가 무엇에 접근하나, 데이터를 어떻게 지키나"를 설계 관점에서 묻는 도메인입니다.
각 섹션 끝의 **관련 오답**을 누르면 그 개념에서 틀린 문제로 가고, 오답 파일에서는 다시 이 섹션으로 돌아옵니다.

- 전체 오답 목록: [오답노트](../wrong-answers/README.md)

## 목차
1. [AWS 리소스 보안 접근 설계](#secure-access)
2. [안전한 워크로드·애플리케이션 설계](#secure-workloads)
3. [데이터 보안 제어](#data-security)

---

<a id="secure-access"></a>
## 1. AWS 리소스 보안 접근 설계

> 시험 가이드 Task 1.1: Design secure access to AWS resources
> 다루는 회차: #1

**시험 가이드 키워드**: IAM 사용자·그룹·역할·정책, 정책 평가 로직, STS·역할 위임, 페더레이션, IAM Identity Center, Organizations·SCP, Control Tower, 최소 권한, MFA

**정책 평가**
- 기본 거부 → 명시적 Deny 하나라도 있으면 거부 → SCP ∩ 권한 경계 ∩ (자격 증명 정책 또는 리소스 정책) 모두 통과해야 허용
- 권한 경계·SCP는 권한을 주지 않는 상한선(교집합). 위임 + 권한 상승 방지 = 권한 경계
- `Principal`은 리소스 기반 정책(버킷·KMS 키·SQS·역할 신뢰 정책)에만
- 같은 계정: 자격 증명 정책 또는 리소스 정책 하나면 OK / 교차 계정: 양쪽 모두 허용
- 자주 쓰는 Condition: `aws:MultiFactorAuthPresent`, `aws:SourceIp`, `aws:RequestedRegion`, `aws:PrincipalOrgID`
- '못 하게'(예방) = Deny 정책·SCP / '찾아내기'(탐지) = CloudTrail·Config

**역할·STS·페더레이션**
- 역할 = 장기 자격 증명 없음, AssumeRole 시 STS가 임시 자격 증명(세션 토큰 포함, 만료) 발급
- 신뢰 정책 = 누가 맡나 / 권한 정책 = 무엇을 하나
- EC2 = 인스턴스 프로파일, Lambda = 실행 역할. 코드·환경 변수에 액세스 키는 오답
- 서드파티 접근 = 교차 계정 역할 + External ID(혼동된 대리인 방지)
- 직원 + 여러 계정 = IAM Identity Center(권한 세트) / 앱 고객 = Cognito(사용자 풀 = 로그인, 자격 증명 풀 = 임시 AWS 자격 증명)

**Organizations·SCP·Control Tower**
- 다중 계정 이유: 사고 격리, 비용 구분, 한도 분리. 통합 결제 = 사용량 합산 할인, RI·SP 공유
- SCP: OU·계정에 붙는 상한선, 상속(교집합), 멤버 계정 루트까지 제한, 관리 계정만 예외. '계정 관리자도 우회 불가' = SCP
- Control Tower: 랜딩 존 자동 구성, Account Factory, 가드레일(예방 = SCP, 탐지 = Config)


관련 오답: [Principal은 리소스 기반 정책에만](../wrong-answers/2026-12-08-d1-principal-resource-policy.md), [권한 위임 + 권한 상승 방지 = 권한 경계](../wrong-answers/2026-12-08-d1-permission-boundary-delegation.md), [직원 + 여러 계정 = Identity Center, 앱 고객 = Cognito](../wrong-answers/2026-12-08-d1-identity-center-vs-cognito.md), [SCP는 관리 계정만 예외, 멤버 루트도 막는다](../wrong-answers/2026-12-08-d1-scp-management-account.md), [Control Tower 가드레일: 예방 = SCP, 탐지 = Config](../wrong-answers/2026-12-08-d1-control-tower-detective-config.md), [AWS 서비스 간 권한 = IAM 역할 (액세스 키는 어디에 둬도 오답)](../wrong-answers/2026-12-17-d1-lambda-execution-role.md)

---

<a id="secure-workloads"></a>
## 2. 안전한 워크로드·애플리케이션 설계

> 시험 가이드 Task 1.2: Design secure workloads and applications
> 다루는 회차: #2, #7

**시험 가이드 키워드**: VPC·서브넷, 보안 그룹 vs NACL, 라우팅, NAT 게이트웨이, VPC 엔드포인트, WAF, Shield, GuardDuty, Cognito, Secrets Manager, 외부 연결(VPN, Direct Connect)

**VPC 기본**
- VPC = 리전 단위 사설 네트워크(CIDR, 예 10.0.0.0/16). 서브넷 = AZ 하나에만 속함, 서브넷마다 IP 5개 예약
- 퍼블릭/프라이빗 차이 = 라우팅 테이블에 `0.0.0.0/0 → IGW` 경로 유무
- 인터넷 통신 3조건: IGW 경로 + 퍼블릭 IP/EIP + SG·NACL 허용
- NAT 게이트웨이: 퍼블릭 서브넷에 두고 프라이빗의 `0.0.0.0/0 → NAT`. 나가기만 가능. AZ 단위라 AZ마다 하나. IPv6 나가기 전용 = 송신 전용 IGW

**보안 그룹 vs NACL** (방향은 서버 기준: 인바운드 = 서버로 들어옴)

| | 보안 그룹 | NACL |
|---|---|---|
| 위치 | ENI(인스턴스) | 서브넷 |
| 상태 | stateful(응답 자동 허용) | stateless(응답용 임시 포트 1024-65535 따로 허용) |
| 규칙 | 허용만 | 허용 + 거부 |
| 평가 | 전부 보고 하나라도 허용 | 낮은 번호부터 첫 일치 |
- 방향 공식: 내가(이 서버가) 먼저 걸면 아웃바운드, 남이 걸어오면 인바운드. 포트는 받는 쪽 문 번호. EC2 → 외부 API 443 = SG 아웃바운드 443
- 특정 IP 차단 = NACL. SG 소스로 다른 SG 참조 → Auto Scaling에도 자동 적용
- EC2 → RDS = DB 보안 그룹 인바운드 + DB 포트 + 소스 = 앱 SG(예: sg-db 인바운드 3306, 소스 sg-app). SG에선 임시 포트 신경 X
- 포트 = 그 서비스가 연결을 기다리는 문 번호(여는 건 SG 규칙): SSH 22, HTTP 80, HTTPS 443, MySQL·Aurora MySQL 3306, PostgreSQL 5432, SQL Server 1433, Oracle 1521, Redis 6379, NFS(EFS) 2049
- HTTPS = HTTP + TLS(구 SSL). SSH는 별개 프로토콜(원격 터미널 접속). 22번 안 열고 EC2 접속 = Systems Manager Session Manager


- #6: VPC 엔드포인트 = 프라이빗 서브넷에서 인터넷·NAT 없이 AWS 서비스로 가는 내부 통로. 게이트웨이 = S3·DynamoDB 두 개만(라우팅, 무료) / 인터페이스 = 나머지 전부(Secrets Manager, SQS, KMS, SSM…, ENI, 유료)

**#7: 보안 서비스 (막는 것 vs 찾는 것)**
- L3/L4 = IP·포트·연결, L7 = HTTP 내용(URL·헤더·본문)
- Shield Standard = 무료·자동 L3/L4 DDoS / Shield Advanced = 유료, 24시간 대응팀(SRT), DDoS로 늘어난 확장 비용 보상, CloudFront·Route 53·Global Accelerator·ALB·EIP 보호
- WAF = L7 규칙 묶음(웹 ACL). CloudFront·ALB·API Gateway·AppSync·Cognito 사용자 풀에만(NLB·EC2 X). SQL 인젝션·XSS, IP 세트, 지리적 일치(국가), 속도 기반 규칙(IP별 요청 수), 관리형 규칙
- 웹 ACL vs NACL: 웹 ACL = WAF, HTTP 내용·국가·속도 / NACL = 서브넷, IP·포트만, 규칙 수 적음. SQL 인젝션·국가·속도가 나오면 NACL·SG 보기는 지움
- Network Firewall = VPC 전체 트래픽 양방향 검사, IDS/IPS, 아웃바운드 도메인 필터링
- Firewall Manager = Organizations 여러 계정에 WAF·Shield Advanced·SG·Network Firewall 정책 일괄 + 새 리소스 자동 (SCP는 API 거부만, WAF를 붙여 주지 못함)
- GuardDuty = 위협 탐지, 에이전트 X(CloudTrail·VPC 흐름 로그·DNS 로그 분석). 악성 IP·채굴 통신, 낯선 나라 루트 로그인. 자동 대응 = GuardDuty → EventBridge → Lambda
- Inspector = 취약점(CVE·패치·네트워크 노출), EC2(SSM 에이전트)·ECR 이미지·Lambda
- Macie = S3 객체 안 개인정보(PII), S3 전용 / Detective = 사고 근본 원인 조사(그래프) / Security Hub = 보안 결과 통합 대시보드·모범 사례 점수
- CloudFront 앞단: OAC(+버킷 정책) = S3 직접 접근 차단, 지리적 제한 = 국가 차단, CloudFront에 WAF·Shield Advanced
- NLB(L4) = TCP/UDP, 초저지연, AZ별 고정 IP, WAF 불가 / AppSync = 관리형 GraphQL API(+실시간 구독)

관련 오답: [NAT 게이트웨이는 퍼블릭 서브넷에](../wrong-answers/2026-12-08-d1-nat-in-public-subnet.md), [내가 걸면 아웃바운드: EC2 → 외부 API 443](../wrong-answers/2026-12-10-d1-sg-outbound-direction.md), [게이트웨이 엔드포인트는 S3·DynamoDB만, 나머지는 인터페이스](../wrong-answers/2026-12-17-d1-interface-vs-gateway-endpoint.md)

---

<a id="data-security"></a>
## 3. 데이터 보안 제어

> 시험 가이드 Task 1.3: Determine appropriate data security controls
> 다루는 회차: #4, #6

**시험 가이드 키워드**: 저장 중·전송 중 암호화, KMS 키 정책·로테이션, ACM, S3 암호화·버킷 정책·Object Lock, 백업·복제, 데이터 수명 주기

**#4: S3 데이터 보호**
- 버전 관리 = 덮어쓰기·삭제해도 이전 버전 보관, 삭제는 '삭제 마커'. 실수 삭제 복구 1순위. 영구 삭제에 MFA 요구 = MFA Delete
- 복제: CRR(다른 리전, DR·지연·규정) / SRR(같은 리전, 로그 모으기·운영→테스트 계정). 양쪽 버전 관리 필수, 다른 계정 가능, 켠 뒤 새 객체만(기존 = S3 Batch Replication)
- 저장 시 암호화(새 객체 기본 SSE-S3)

| 방식 | 키 | 키워드 |
|---|---|---|
| SSE-S3 | AWS가 전부 | 기본값 |
| SSE-KMS | KMS 키(키 정책으로 통제) | 키 사용 감사(CloudTrail), 권한 분리 |
| SSE-C | 고객이 요청마다 보냄, AWS는 저장 안 함 | 키는 회사가, 암호화 작업은 S3가 / HTTPS 필수 |
| 클라이언트 측 | 고객이 올리기 전에 직접 | AWS가 평문·키를 한 번도 못 봄 |
- SSE-C vs 클라이언트 측 = 누가 암호화하느냐. SSE-C는 S3가 잠깐 평문과 키를 쥠(택배기사에게 열쇠 주고 잠가 달라기), 클라이언트 측은 잠근 금고째 보냄
- 전송 중 = HTTPS. 강제하려면 버킷 정책 `aws:SecureTransport = false` → Deny
- Presigned URL: 만든 주체 권한으로 서명, 만료(최대 7일), 받는 사람은 AWS 계정 불필요. 비공개 파일 임시 다운로드, 앱 → S3 직접 업로드(PUT)
- 접근 제어: 퍼블릭 액세스 차단(기본 켜짐), 버킷 정책(리소스 기반, Principal / 교차 계정은 양쪽 허용), ACL은 기본 비활성. 비공개 버킷 + CloudFront = OAC
- Object Lock(WORM): 거버넌스 모드 = 특별 권한이면 해제 가능 / 규정 준수 모드 = 루트 포함 아무도 기간 내 삭제·단축 불가 / 법적 보존 = 기간 없이 해제 때까지

**#6: KMS·Secrets Manager·ACM**
- KMS = 키만 보관(데이터 저장 X). 다른 서비스(S3·EBS·RDS·DynamoDB·SQS…)가 키를 빌려 씀. 키는 KMS 밖으로 안 나옴 → Encrypt/Decrypt API로 '대신 해 줘'(4KB 이하), 큰 데이터 = 봉투 암호화(GenerateDataKey로 데이터 키 받아 내 쪽에서 암호화, 암호화된 데이터 키는 데이터 옆에 저장). 모든 사용 CloudTrail 기록
- 키 종류: AWS 관리형(aws/s3 등, 정책·교체 변경 X, 다른 계정 공유 X) / 고객 관리형(키 정책, 자동 교체, 비활성화, 교차 계정 허용) / AWS 소유(안 보임). 키는 용도·환경·팀별로 여러 개
- 키 정책 = 리소스 기반 정책. 교차 계정 = 키 정책 + 상대 IAM 양쪽. 암호화된 스냅샷 공유 = 스냅샷 공유 + 키 정책 허용. SSE-KMS 객체 AccessDenied = kms:Decrypt 확인
- 리전 서비스: 다른 리전 복사 = 그 리전 키로 재암호화. 같은 키 여러 리전 = 멀티 리전 키
- CloudHSM = 내 VPC의 전용(싱글 테넌트) HSM, 키는 나만(AWS 접근 X, 잃어버리면 끝), HA·백업도 내 몫, PKCS#11·JCE·CNG. KMS = AWS 운영 공용 HSM + 내 정책(은행 대여 금고 vs 집 금고)
- Secrets Manager = 비밀 저장 + 자동 교체(RDS·Aurora 연동), 항상 KMS 암호화, 리전 복제 / Parameter Store = 설정값 저장(계층 경로, 버전, IAM 경로별 권한), SecureString일 때만 KMS, 표준 무료, 자동 교체 X
- AWS 밖 비밀(DB 비밀번호·외부 API 키)만 Secrets Manager에. AWS 서비스 권한은 IAM 역할(액세스 키를 Secrets Manager에 넣는 건 오답)
- ACM = SSL/TLS 인증서 무료 발급 + 자동 갱신, ALB·CloudFront·API Gateway에 붙임

관련 오답: 없음

---
