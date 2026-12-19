# [도메인 1] AWS 서비스 간 권한 = IAM 역할 (액세스 키는 Secrets Manager에 넣어도 오답)

- 날짜: 2026-12-17
- 출처: #6 섞인 문제 M06-03
- 도메인 / Task: 1 / 1.1
- 다시 맞혔나: ☑ 1회 (2026-12-19 #7 복습 R07-02) ☐ 2회

## 문제
Lambda 함수가 DynamoDB 테이블에 항목을 써야 한다. 보안 모범 사례에 맞는 권한 부여 방법은?
- A. IAM 사용자 액세스 키를 Lambda 환경 변수에 넣는다
- B. DynamoDB 테이블의 보안 그룹에서 Lambda를 허용한다
- C. IAM 사용자 액세스 키를 Secrets Manager에 넣고 Lambda가 읽어 쓴다
- D. Lambda 실행 역할에 그 테이블에 대한 dynamodb:PutItem을 허용하는 정책을 붙인다

## 내 답 / 정답
- 내 답: C (IAM 사용자 액세스 키를 Secrets Manager에 넣고 Lambda가 읽어 씀)
- 정답: D (Lambda 실행 역할에 dynamodb:PutItem 허용 정책)

## 왜 틀렸나
함정: 방금 배운 'Secrets Manager = 안전한 보관'에 끌림. 금고에 넣어도 여전히 IAM 사용자의 장기 액세스 키라는 점을 놓침.

## 핵심 정리 (한 줄)
- AWS 서비스 → AWS 서비스 권한은 무조건 IAM 역할(Lambda = 실행 역할, EC2 = 인스턴스 프로파일). 임시 자격 증명이 자동으로 주어지고 교체돼서 저장할 키가 없음. '액세스 키'가 들어간 보기는 저장 위치와 상관없이 지운다.

## 같이 외울 것
- Secrets Manager는 AWS 밖의 비밀(DB 비밀번호, 외부 API 키)을 담는 곳. Lambda가 Secrets Manager를 읽을 때도 실행 역할 권한으로 읽음.
- DynamoDB는 VPC 안 서버가 아니라 보안 그룹이 없음. 접근 제어 = IAM.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain1-secure-architectures.md#secure-access)
