# [도메인 1] 게이트웨이 엔드포인트는 S3·DynamoDB만, 나머지는 인터페이스 엔드포인트

- 날짜: 2026-12-17
- 출처: #6 실전문제 P06-11
- 도메인 / Task: 1 / 1.2
- 다시 맞혔나: ☑ 1회 (2026-12-17 #6 섞인 문제 M06-02) ☐ 2회

## 문제
프라이빗 서브넷의 EC2 앱이 Secrets Manager에서 DB 비밀번호를 읽어야 한다. 자격 증명을 서버에 저장하면 안 되고, 트래픽이 인터넷을 거치면 안 된다. 이 VPC에는 NAT 게이트웨이가 없다.
- A. EC2에 IAM 역할(인스턴스 프로파일)을 붙이고, Secrets Manager용 인터페이스 VPC 엔드포인트를 만든다
- B. IAM 사용자 액세스 키를 EC2에 저장하고 NAT 게이트웨이를 추가한다
- C. EC2에 IAM 역할을 붙이고, Secrets Manager용 게이트웨이 VPC 엔드포인트를 만든다
- D. EC2를 퍼블릭 서브넷으로 옮기고 IAM 역할을 붙인다

## 내 답 / 정답
- 내 답: C (IAM 역할 + Secrets Manager용 게이트웨이 VPC 엔드포인트)
- 정답: A (IAM 역할 + Secrets Manager용 인터페이스 VPC 엔드포인트)

## 왜 틀렸나
개념 구분 부족: 엔드포인트 종류마다 지원 서비스가 정해져 있다는 걸 몰랐음. Secrets Manager에는 게이트웨이 엔드포인트가 없음.

## 핵심 정리 (한 줄)
- 게이트웨이 엔드포인트 = S3·DynamoDB 두 개만(라우팅 테이블에 경로 추가, 무료). 그 밖의 서비스(Secrets Manager, SQS, SNS, KMS, SSM, CloudWatch, Kinesis…) = 인터페이스 엔드포인트(PrivateLink, 서브넷에 사설 IP ENI, 유료).

## 같이 외울 것
- VPC 엔드포인트 = 프라이빗 서브넷에서 인터넷·NAT 없이 AWS 서비스로 가는 내부 통로.
- 자격 증명 저장 X = EC2 인스턴스 프로파일 / Lambda 실행 역할.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain1-secure-architectures.md#secure-workloads)
