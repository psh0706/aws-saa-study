# [도메인 3] 스키마 유연 + 초당 대량 쓰기 = DynamoDB (Aurora Serverless 아님)

- 날짜: 2026-12-16
- 출처: #5 실전문제 P05-07
- 도메인 / Task: 3 / 3.3
- 다시 맞혔나: ☑ 1회 (2026-12-16 #6 복습 R06-02) ☐ 2회

## 문제
수백만 개 IoT 센서가 초당 수십만 건의 측정값을 보낸다. 센서 ID와 시각으로 조회하고, 센서 종류마다 속성이 다르다. 트래픽은 예측하기 어렵고 서버 관리는 하고 싶지 않다.
- A. DynamoDB 온디맨드 모드 (파티션 키 센서 ID, 정렬 키 시각)
- B. RDS MySQL에 읽기 복제본 5개
- C. Aurora Serverless v2
- D. Amazon EFS에 센서별 파일로 저장

## 내 답 / 정답
- 내 답: C (Aurora Serverless v2)
- 정답: A (DynamoDB 온디맨드 모드)

## 왜 틀렸나
키워드 놓침: 직전에 푼 문제(P05-04)의 '예측 불가 + 관리 최소 = Serverless v2'만 보고 고름. '속성이 다름', '초당 수십만 건 쓰기'를 결정 키워드로 보지 않음.

## 핵심 정리 (한 줄)
- '예측 불가·서버리스'는 Aurora Serverless와 DynamoDB 공통 키워드. 결정 키워드는 관계형/SQL/MySQL 호환(→ Aurora) vs 스키마 유연/키-값/초당 대량 쓰기(→ DynamoDB).

## 같이 외울 것
- Aurora는 Writer 1대라 쓰기 확장에 한계(복제본은 읽기만 늘림). DynamoDB는 파티션으로 쓰기도 수평 확장.
- '센서 ID + 시각으로 조회' = 파티션 키 + 정렬 키 구조. 시계열 전용 DB가 보기에 있으면 Timestream도 후보.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain3-high-performing-architectures.md#hp-database)
