# #4회차 실전문제: S3·EBS·EFS·FSx·하이브리드 스토리지

## ① S3 스토리지 클래스·수명 주기

**P04-01.** 병원이 규정상 진료 기록을 10년간 보관해야 한다. 감사 때 외에는 거의 조회하지 않고, 요청 시 48시간 안에만 복원하면 된다. 가장 비용 효율적인 방법은? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. S3 Glacier Instant Retrieval에 저장한다
- B. S3 Standard-IA에 저장한다
- C. S3 Glacier Deep Archive에 저장한다
- D. S3 Glacier Flexible Retrieval에 저장한다

<details><summary>정답</summary>

정답: C
해설: 규정 장기 보관 + 12~48시간 복원 OK + 최저가 = Deep Archive. Flexible도 조건은 맞지만 더 비쌈. Instant·Standard-IA는 밀리초가 필요 없는데 비쌈.
</details>

**P04-02.** 사용자가 올린 원본 이미지(재생성 불가). 처음 30일은 자주 조회, 이후 드물지만 요청 시 밀리초 안에 보여야 하고, 1년 후 삭제해도 된다. 운영 부담이 가장 적고 비용 효율적인 방법은? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. 수명 주기 규칙으로 30일 후 Standard-IA로 전환하고 365일 후 만료시킨다
- B. 수명 주기 규칙으로 30일 후 Glacier Flexible Retrieval로 전환하고 365일 후 만료시킨다
- C. Intelligent-Tiering에 저장하고 EC2의 cron 스크립트로 1년 지난 객체를 삭제한다
- D. 수명 주기 규칙으로 30일 후 One Zone-IA로 전환하고 365일 후 만료시킨다

<details><summary>정답</summary>

정답: A
해설: 밀리초 + 여러 AZ + 자동 삭제 = Standard-IA 전환 + 만료. B는 복원 대기로 밀리초 위반, C는 삭제를 서버로 해서 운영 부담, D는 재생성 불가 원본을 AZ 1개에.
</details>

**P04-03.** 원본에서 자동 생성한 썸네일(잃어도 재생성 가능). 가끔 조회되지만 조회 시 즉시 보여야 한다. 비용을 가장 낮추려면? → [개념](../../notes/domain4-cost-optimized-architectures.md#cost-storage)
- A. S3 Standard
- B. S3 One Zone-IA
- C. S3 Glacier Deep Archive
- D. S3 Standard-IA

<details><summary>정답</summary>

정답: B
해설: 재생성 가능 + 가끔 + 즉시 = One Zone-IA(Standard-IA보다 약 20% 저렴). Deep Archive는 즉시 불가.
</details>

## ② S3 버전 관리·복제·암호화·presigned URL

**P04-04.** 금융 회사가 거래 기록을 S3에 저장하며, 규정상 7년 동안 어떤 사용자도(루트 포함) 객체를 삭제하거나 덮어쓸 수 없어야 한다. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. S3 Object Lock을 거버넌스 모드로 설정한다
- B. S3 Object Lock을 규정 준수(Compliance) 모드로 설정하고 보존 기간을 7년으로 둔다
- C. 버전 관리와 MFA Delete를 활성화한다
- D. 버킷 정책에 s3:DeleteObject를 거부하는 문을 추가한다

<details><summary>정답</summary>

정답: B
해설: 루트 포함 아무도 = 규정 준수 모드. 거버넌스는 특별 권한으로 해제 가능, MFA Delete는 MFA 가진 루트가 지울 수 있음, 버킷 정책은 관리자가 수정 가능.
</details>

**P04-05.** 모바일 앱 사용자가 프로필 사진을 비공개 S3 버킷에 올린다. 대용량 트래픽이 백엔드 서버를 거치지 않아야 하고, 앱 사용자에게 AWS 자격 증명을 주면 안 된다. → [개념](../../notes/domain1-secure-architectures.md#data-security)
- A. 버킷에 퍼블릭 쓰기 권한을 허용한다
- B. 앱 사용자마다 IAM 사용자를 만들어 액세스 키를 배포한다
- C. 사진을 EC2 백엔드로 보내고 서버가 S3에 업로드한다
- D. 백엔드가 업로드용(PUT) presigned URL을 발급하고 앱이 그 URL로 S3에 직접 올린다

<details><summary>정답</summary>

정답: D
해설: 서버는 URL만 발급, 파일은 앱 → S3 직행. A는 보안 사고, B는 자격 증명 배포 금지 위반, C는 서버 경유.
</details>

**P04-06.** 서울 리전 S3 버킷에 올라오는 새 객체를 재해 복구를 위해 도쿄 리전 버킷에도 자동 복사해야 한다. 운영 부담이 가장 적은 방법은? → [개념](../../notes/domain2-resilient-architectures.md#high-availability)
- A. 같은 리전 복제(SRR)를 설정한다
- B. 수명 주기 규칙으로 객체를 도쿄 리전으로 전환한다
- C. 두 버킷에 버전 관리를 켜고 교차 리전 복제(CRR)를 설정한다
- D. EC2에서 매일 aws s3 sync를 실행하는 cron 작업을 만든다

<details><summary>정답</summary>

정답: C
해설: 다른 리전 자동 사본 = CRR(양쪽 버전 관리). SRR은 같은 리전, 수명 주기는 리전 이동 불가, cron은 운영 부담 + 지연.
</details>

## ③ EBS·인스턴스 스토어·EFS·FSx

**P04-07.** EC2에 직접 설치한 관계형 DB가 지속적으로 200,000 IOPS와 밀리초 미만 지연을 요구한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. 범용 SSD (gp3)
- B. 처리량 최적화 HDD (st1)
- C. 프로비저닝된 IOPS SSD (io2 Block Express)
- D. 콜드 HDD (sc1)

<details><summary>정답</summary>

정답: C
해설: 초고 IOPS DB = io2 Block Express(최대 256,000 IOPS). gp3는 상한이 낮고, HDD는 랜덤 IOPS에 약함.
</details>

**P04-08.** S3에 저장된 수백 TB로 머신러닝 학습. 수백 대 노드가 매우 높은 처리량으로 파일 시스템처럼 읽고, 결과는 다시 S3에 저장하고 싶다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. S3 버킷과 연결된 Amazon FSx for Lustre 파일 시스템을 만든다
- B. DataSync로 S3 데이터를 EFS에 복사해 마운트한다
- C. Amazon FSx for Windows File Server에 데이터를 복사한다
- D. 각 노드에 st1 EBS 볼륨을 붙이고 데이터를 나눠 복사한다

<details><summary>정답</summary>

정답: A
해설: HPC·ML + S3 연동 = FSx for Lustre(S3 객체를 파일처럼 읽고 결과를 S3로 내보냄).
</details>

**P04-09.** ap-northeast-2a의 EC2에 붙은 EBS 볼륨 데이터를 ap-northeast-2c에 새로 만든 EC2에서 써야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. 볼륨을 분리(detach)한 뒤 2c의 EC2에 바로 연결(attach)한다
- B. 볼륨의 스냅샷을 만들고, 그 스냅샷으로 2c에 새 볼륨을 만들어 연결한다
- C. EBS Multi-Attach를 켜서 두 EC2에 동시에 연결한다
- D. 데이터를 인스턴스 스토어로 옮긴 뒤 인스턴스 스토어를 2c로 이동한다

<details><summary>정답</summary>

정답: B
해설: EBS는 만들어진 AZ에 묶임 → AZ·리전을 넘으려면 스냅샷(S3에 저장)을 거침. Multi-Attach는 같은 AZ 안에서만(io1/io2). 인스턴스 스토어는 이동 개념 없음.
</details>

## ④ Storage Gateway·DataSync·Transfer Family

**P04-10.** 온프레미스 앱이 NFS로 로그 파일을 계속 쓴다. 파일이 S3 객체로 저장돼 Athena로 분석되길 원하고, 최근 파일은 온프레미스에서 낮은 지연으로 읽어야 한다. 앱은 수정하면 안 된다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. Volume Gateway 캐시 모드를 배포한다
- B. DataSync로 매일 한 번 S3에 복사한다
- C. Direct Connect를 통해 Amazon EFS를 온프레미스에 마운트한다
- D. S3 File Gateway를 배포하고 앱이 그 NFS 공유에 쓰게 한다

<details><summary>정답</summary>

정답: D
해설: NFS 그대로 + 파일 1개 = S3 객체 1개 + 로컬 캐시 = S3 File Gateway. Volume Gateway는 블록이라 S3에서 파일이 안 보임, DataSync는 하루 지연, EFS는 S3 객체가 아님.
</details>

**P04-11.** 파트너사 20곳이 매일 SFTP로 정산 파일을 올린다. 직접 운영하던 SFTP 서버를 없애고 S3에 저장하고 싶고, 파트너사의 SFTP 클라이언트는 바꾸지 않아야 한다. → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. AWS Transfer Family로 S3를 백엔드로 하는 SFTP 엔드포인트를 만든다
- B. 각 파트너사에 S3 File Gateway를 설치해 달라고 요청한다
- C. 각 파트너사에 DataSync 에이전트를 설치한다
- D. Auto Scaling 그룹의 EC2에 SFTP 서버를 설치하고 S3에 복사하는 스크립트를 돌린다

<details><summary>정답</summary>

정답: A
해설: 관리형 SFTP 입구 + S3 = Transfer Family. 외부 회사에 장비 설치 요구는 비현실적, EC2 SFTP는 서버 직접 운영.
</details>

**P04-12.** 온프레미스 NFS 파일 서버 50TB를 Amazon EFS로 이전하고, 완전 전환일까지 매일 밤 변경된 파일만 다시 복사해야 한다. 1Gbps 네트워크 연결이 있다. 운영 부담이 가장 적은 방법은? → [개념](../../notes/domain3-high-performing-architectures.md#hp-storage)
- A. EC2에서 rsync cron 작업을 만들어 매일 밤 돌린다
- B. S3 File Gateway로 S3에 올린 뒤 S3에서 EFS로 복사한다
- C. DataSync 에이전트를 설치하고 EFS를 대상으로 하는 작업을 매일 밤 스케줄로 실행한다
- D. Snowball Edge 장비를 매일 주문해 변경분을 보낸다

<details><summary>정답</summary>

정답: C
해설: 반복 동기화 = 온라인 DataSync(변경분만 자동, EFS 공식 대상). Snowball은 배송에 며칠 걸리는 일회성 오프라인 이전용, 1Gbps면 50TB는 온라인으로 약 5일.
</details>
