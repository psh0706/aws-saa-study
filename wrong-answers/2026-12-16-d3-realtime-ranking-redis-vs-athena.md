# [도메인 3] 밀리초 순위·집계 = ElastiCache Redis (Firehose·Athena 아님)

- 날짜: 2026-12-16
- 출처: #6 실전문제 P06-06
- 도메인 / Task: 3 / 3.3
- 다시 맞혔나: ☑ 1회 (2026-12-19 #7 섞인 문제 M07-01) ☐ 2회

## 문제
모바일 게임에서 플레이어 점수가 계속 갱신되고, 상위 100명 순위를 밀리초 단위로 즉시 보여줘야 한다.
- A. 점수를 Kinesis Data Streams에 넣고 소비자가 매번 순위를 계산한다
- B. 점수를 Redshift에 저장하고 ORDER BY로 조회한다
- C. ElastiCache for Redis의 정렬된 집합(Sorted Set)에 점수를 저장한다
- D. Firehose로 S3에 쌓고 Athena로 조회한다

## 내 답 / 정답
- 내 답: D (Firehose로 S3에 쌓고 Athena로 조회)
- 정답: C (ElastiCache for Redis의 정렬된 집합)

## 왜 틀렸나
키워드 순서 착각: '계속 갱신', '초당 수만 건'을 보고 수집 파이프라인(Firehose·Athena)부터 떠올림. 문제가 실제로 묻는 건 '결과를 얼마나 빨리 보여 주냐(밀리초)'.

## 핵심 정리 (한 줄)
- 조회 속도 요구부터 본다. 밀리초·즉시 순위·카운트 = 인메모리(ElastiCache Redis: INCR, Sorted Set). Firehose(수십 초~분 버퍼) + Athena(S3 훑기, 초 단위) = 느긋한 분석.

## 같이 외울 것
- 리더보드·실시간 투표·실시간 랭킹 = Redis Sorted Set. DynamoDB 읽기 마이크로초 + 코드 변경 최소 = DAX.
- Redshift = 대용량 분석 DW(초 단위), Athena = S3 위 SQL(서버리스, 초 단위), Firehose = 적재(거의 실시간).

## 다시 틀린 기록
- 2026-12-17 #6 섞인 문제 M06-01: 초당 수만 표 실시간 투표, 득표·순위 밀리초 → 또 'Firehose → S3 → Athena'를 고름. 정답 ElastiCache Redis 카운터 + Sorted Set. 시험 전 복습 1순위.
- 2026-12-19 #7 시작 복습 R07-01: 퀴즈 게임 점수 초당 수만 건, 상위 100명 밀리초 → 세 번째로 'Firehose → S3 → Athena'를 고름. Firehose = 버퍼에 모아 파일로 쓰는 적재, Athena = 쿼리마다 S3 스캔이라 앱 화면 응답 경로에는 못 들어감을 다시 정리. 같은 날 섞인 문제 M07-01(e스포츠 투표 순위, ZINCRBY)에서 맞힘.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain3-high-performing-architectures.md#hp-database)
