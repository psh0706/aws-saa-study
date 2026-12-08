# [도메인 1] Control Tower 가드레일: 예방 = SCP, 탐지 = Config

- 날짜: 2026-12-08
- 출처: #1 개념확인 C01-09
- 도메인 / Task: 1 / 1.1
- 다시 맞혔나: ☐ 1회 ☐ 2회

## 문제
Control Tower 탐지형 가드레일은 내부적으로 무엇으로 동작하나?
- A. SCP
- B. GuardDuty
- C. CloudTrail
- D. AWS Config 규칙

## 내 답 / 정답
- 내 답: A
- 정답: D

## 왜 틀렸나
예방과 탐지 구분 못 함.

## 핵심 정리 (한 줄)
- 예방 = 요청 자체를 Deny(SCP). 탐지 = 설정을 기록하고 규칙 위반을 찾아냄(Config).

## 같이 외울 것
- 예방 vs 감지 구분은 SAA에서 반복 출제(P01-03도 같은 축).

---
📖 개념 다시 보기: [notes 섹션](../notes/domain1-secure-architectures.md#secure-access)
