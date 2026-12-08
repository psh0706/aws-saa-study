# [도메인 1] 직원 + 여러 계정 = Identity Center, 앱 고객 = Cognito

- 날짜: 2026-12-08
- 출처: #1 실전 P01-04
- 도메인 / Task: 1 / 1.1
- 다시 맞혔나: ☐ 1회 ☐ 2회

## 문제
직원 500명이 사내 AD 계정으로 Organizations의 AWS 계정 20개에 로그인, 계정·부서별 권한. 관리 부담 최소?
- A. 계정마다 IAM 사용자 + 그룹
- B. Cognito 사용자 풀
- C. IAM Identity Center + AD 연결 + 권한 세트
- D. 공용 IAM 사용자

## 내 답 / 정답
- 내 답: B
- 정답: C

## 왜 틀렸나
헷갈린 서비스: 둘 다 '페더레이션 로그인'.

## 핵심 정리 (한 줄)
- 누가 로그인하나로 구분. 직원이 AWS 계정(콘솔·CLI)에 = Identity Center. 우리 앱의 고객이 AWS 리소스에 = Cognito.

## 같이 외울 것
- Cognito 사용자 풀 = 회원 로그인(JWT), 자격 증명 풀 = 임시 AWS 자격 증명.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain1-secure-architectures.md#secure-access)
