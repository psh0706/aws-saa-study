# #1회차 개념확인문제: IAM 심화

**C01-01.** 사용자 정책은 `s3:*` Allow, 그 사용자가 속한 그룹 정책은 `s3:DeleteObject` Deny. 객체를 삭제할 수 있나? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 있다, 사용자 정책이 우선
- B. 없다, 명시적 Deny가 우선
- C. 있다, 더 넓은 권한이 우선
- D. 붙은 순서에 따라 다르다

<details><summary>정답</summary>

정답: B
해설: 정책이 어디에 붙었든 우선순위는 없다. 모두 모아서 Deny가 하나라도 있으면 거부.
</details>

**C01-02.** 역할의 자격 증명 정책은 AdministratorAccess, 권한 경계는 `s3:*`만 허용. EC2를 시작할 수 있나? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 있다, Admin이 모든 권한
- B. 없다, 실제 권한은 교집합(S3만)
- C. 있다, 경계는 S3에만 적용
- D. 없다, 경계가 있으면 전부 막힘

<details><summary>정답</summary>

정답: B
해설: 권한 경계는 권한을 주지 않는 필터(상한선). 교집합인 S3만 가능.
</details>

**C01-03.** `Principal` 요소가 들어가는 정책은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 자격 증명 기반 정책
- B. S3 버킷 정책
- C. SCP
- D. 권한 경계

<details><summary>정답</summary>

정답: B
해설: Principal = '누가'. 리소스에 붙는 리소스 기반 정책(버킷 정책, KMS 키 정책, 역할 신뢰 정책)에만 있다.
</details>

**C01-04.** EC2 앱이 S3에 접근하는 가장 안전한 방법은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 액세스 키를 설정 파일에
- B. 액세스 키를 환경 변수에 두고 90일마다 교체
- C. 루트 키를 Secrets Manager에
- D. IAM 역할을 인스턴스 프로파일로 연결

<details><summary>정답</summary>

정답: D
해설: 역할 = STS 임시 자격 증명, 자동 만료. 장기 키는 유출 위험.
</details>

**C01-05.** IAM 역할의 신뢰 정책이 정하는 것은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 누가 이 역할을 맡을 수 있는지
- B. 맡은 뒤 할 수 있는 작업
- C. 세션 유지 시간만
- D. 접근 가능한 리전

<details><summary>정답</summary>

정답: A
해설: 신뢰 정책 = 누가(Principal), 권한 정책 = 무엇을.
</details>

**C01-06.** STS가 발급하는 자격 증명의 특징은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 만료가 없다
- B. IAM 사용자 비밀번호와 같다
- C. 세션 토큰을 포함하고 시간이 지나면 만료된다
- D. 루트만 발급받는다

<details><summary>정답</summary>

정답: C
해설: 액세스 키 + 시크릿 키 + 세션 토큰, 15분~12시간.
</details>

**C01-07.** SCP가 적용되지 않는 대상은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 멤버 계정의 루트 사용자
- B. 멤버 계정의 IAM 역할
- C. 조직의 관리 계정
- D. OU 안 멤버 계정의 IAM 사용자

<details><summary>정답</summary>

정답: C
해설: SCP는 멤버 계정의 루트까지 막는다. 예외는 관리 계정뿐.
</details>

**C01-08.** Organizations 통합 결제의 이점은? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. 계정마다 청구서를 따로 받는다
- B. 사용량 합산 볼륨 할인 + RI·Savings Plans 할인 공유
- C. Business Support 무료
- D. 미사용 리소스 자동 종료

<details><summary>정답</summary>

정답: B
해설: 청구서 하나, 사용량 합산.
</details>

**C01-09.** Control Tower 탐지형 가드레일은 내부적으로 무엇으로 동작하나? → [개념](../../notes/domain1-secure-architectures.md#secure-access)
- A. SCP
- B. GuardDuty
- C. CloudTrail
- D. AWS Config 규칙

<details><summary>정답</summary>

정답: D
해설: 예방형 = SCP, 탐지형 = Config 규칙.
</details>

