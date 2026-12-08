# #1회차 실전문제: IAM 심화

**P01-01.** 개발팀이 Lambda용 IAM 역할을 직접 만들게 하되, 자기보다 넓은 권한을 가진 역할을 만드는 권한 상승은 막아야 한다. 가장 적절한 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. SCP로 개발 계정의 IAM 사용을 막는다
- B. 역할 생성 시 특정 권한 경계를 반드시 붙이도록 조건을 건다
- C. Access Analyzer로 매일 검토한다
- D. 루트 자격 증명을 공유한다

<details><summary>정답</summary>

정답: B
해설: 권한 위임 + 권한 상승 방지 = 권한 경계. A는 역할 생성 자체를 막아 요구사항 위반.
</details>

**P01-02.** 계정 A의 Lambda가 계정 B의 S3 객체를 읽어야 한다. 최소 권한 구성은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. B 버킷 정책에 A의 실행 역할 허용 + 실행 역할에도 s3:GetObject 허용
- B. B 버킷 정책에만 계정 A 전체 허용
- C. A 실행 역할에만 s3:* 허용
- D. 버킷을 퍼블릭 읽기로

<details><summary>정답</summary>

정답: A
해설: 교차 계정은 양쪽 모두 허용해야 한다.
</details>

**P01-03.** MFA로 로그인하지 않은 사용자의 EC2 종료를 막는 운영 부담 최소 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. ec2:TerminateInstances Deny + aws:MultiFactorAuthPresent=false Condition
- B. CloudTrail 감지 후 알림
- C. Config 규칙
- D. SCP로 EC2 전부 차단

<details><summary>정답</summary>

정답: A
해설: '못 하게' = 예방 = Deny + Condition. B·C는 감지, D는 과함.
</details>

**P01-04.** 직원 500명이 사내 AD 계정으로 Organizations의 AWS 계정 20개에 로그인, 계정·부서별 권한. 관리 부담 최소 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 계정마다 IAM 사용자 + 그룹
- B. Cognito 사용자 풀
- C. IAM Identity Center + AD 연결 + 권한 세트
- D. 공용 IAM 사용자 공유

<details><summary>정답</summary>

정답: C
해설: 직원 + 여러 계정 = Identity Center. Cognito는 앱 고객용.
</details>

**P01-05.** 모바일 앱 사용자(수백만, Google 로그인)가 S3 본인 폴더에 직접 업로드. 장기 자격 증명 금지. 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 사용자마다 IAM 사용자
- B. Cognito 사용자 풀 + 자격 증명 풀로 임시 자격 증명
- C. Identity Center에 등록
- D. 퍼블릭 쓰기 + 랜덤 폴더

<details><summary>정답</summary>

정답: B
해설: 앱 고객 = Cognito. 자격 증명 풀이 임시 AWS 자격 증명 발급.
</details>

**P01-06.** 외부 모니터링 SaaS(고객 다수)가 회사 계정을 읽어야 한다. 가장 안전한 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 읽기 전용 IAM 사용자 키 전달
- B. 루트 연결
- C. Identity Center에 업체 직원 등록
- D. 업체 계정을 신뢰하는 읽기 전용 역할 + 신뢰 정책에 External ID 조건

<details><summary>정답</summary>

정답: D
해설: 교차 계정 역할 + External ID로 혼동된 대리인 방지.
</details>

**P01-07.** 계정 40개에서 서울·버지니아 외 리전 사용 금지, 계정 관리자도 우회 불가. 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 루트 OU에 aws:RequestedRegion Deny SCP
- B. 모든 IAM 사용자에 리전 제한 정책
- C. CloudTrail 감지
- D. 권한 경계에 리전 제한

<details><summary>정답</summary>

정답: A
해설: '계정 관리자도 우회 불가' = SCP.
</details>

**P01-08.** 새 계정 수십 개에 중앙 로그·가드레일 자동 적용 + 준수 현황. 운영 부담 최소? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. Organizations + 계정마다 직접 설정
- B. Identity Center로 계정 생성
- C. Control Tower 랜딩 존 + Account Factory
- D. CloudFormation 직접 작성

<details><summary>정답</summary>

정답: C
해설: 다중 계정 모범 사례 자동화 = Control Tower.
</details>

**P01-09.** 조직 내 모든 계정(계속 늘어남)만 버킷을 읽게. 관리 부담 최소? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 계정 ID 모두 나열
- B. 버킷 정책에 aws:PrincipalOrgID 조건
- C. 퍼블릭 읽기
- D. 계정마다 복사

<details><summary>정답</summary>

정답: B
해설: 조건 하나로 새 계정도 자동 포함.
</details>

