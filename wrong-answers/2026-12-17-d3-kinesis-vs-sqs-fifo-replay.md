# [도메인 3] 순서 + 여러 소비자 + 재처리 = Kinesis Data Streams (SQS FIFO 아님)

- 날짜: 2026-12-17
- 출처: #6 섞인 문제 M06-06
- 도메인 / Task: 3 / 3.5
- 다시 맞혔나: ☐ 1회 ☐ 2회

## 문제
주문 이벤트를 고객 ID별로 순서를 지켜 수집하고, 분석 앱 3개가 같은 이벤트를 각자 읽으며, 앱에 버그가 나면 지난 7일치를 다시 처리해야 한다.
- A. SQS FIFO 큐, 메시지 그룹 ID = 고객 ID
- B. SNS FIFO 토픽 → 앱별 SQS FIFO 큐 3개
- C. Amazon Data Firehose → S3
- D. Kinesis Data Streams, 파티션 키 = 고객 ID, 보관 기간 7일

## 내 답 / 정답
- 내 답: A (SQS FIFO 큐, 메시지 그룹 ID = 고객 ID)
- 정답: D (Kinesis Data Streams, 파티션 키 = 고객 ID, 보관 기간 7일)

## 왜 틀렸나
키워드 놓침: 첫 키워드 '순서'만 보고 FIFO로 바로 감. '앱 3개가 각자', '7일치 다시 처리'를 체크하지 않음.

## 핵심 정리 (한 줄)
- 요구를 하나씩 체크해서 지운다. 순서(A·B·D) → 여러 소비자 각자(B·D) → 재처리(D만). '재처리·다시 읽기·재생'이 보이면 SQS 계열은 전부 지운다(꺼내 처리하면 삭제).

## 같이 외울 것
- SQS FIFO = 1:1, 그룹 ID별 순서, 처리 후 삭제. SNS FIFO → SQS FIFO = 순서 + 팬아웃이지만 재처리 X.
- KDS = 파티션 키별 순서, 읽어도 안 지워짐, 보관 기본 24시간~최대 365일, 여러 소비자가 각자 읽음.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain3-high-performing-architectures.md#hp-ingestion)
