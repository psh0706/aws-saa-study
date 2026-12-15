# [도메인 3] 매일 반복 동기화 = DataSync (Snowball은 일회성 오프라인)

- 날짜: 2026-12-12
- 출처: #4 실전문제 P04-12
- 도메인 / Task: 3 / 3.1
- 다시 맞혔나: ☑ 1회 (2026-12-14 #5 복습 R05-03) ☐ 2회

## 문제
온프레미스 NFS 파일 서버의 50TB를 Amazon EFS로 이전하고, 완전 전환하는 날까지 매일 밤 변경된 파일만 다시 복사해야 한다. 회사에는 1Gbps 네트워크 연결이 있다. 운영 부담이 가장 적은 방법은?
- A. EC2에서 rsync cron 작업을 만들어 매일 밤 돌린다
- B. S3 File Gateway로 S3에 올린 뒤 S3에서 EFS로 복사한다
- C. DataSync 에이전트를 설치하고 EFS를 대상으로 하는 작업을 매일 밤 스케줄로 실행한다
- D. Snowball Edge 장비를 매일 주문해 변경분을 보낸다

## 내 답 / 정답
- 내 답: D (Snowball Edge 장비를 매일 주문해 변경분을 보낸다)
- 정답: C (DataSync 에이전트를 설치하고 EFS를 대상으로 하는 작업을 매일 밤 스케줄로 실행한다)

## 왜 틀렸나
키워드 놓침: '50TB = 대용량 = Snowball'로 반응하고 '매일 밤 반복'과 '1Gbps 연결 있음'을 놓침.

## 핵심 정리 (한 줄)
- 반복·주기 동기화는 무조건 온라인(DataSync). Snowball은 배송에 며칠 걸리는 일회성 오프라인 이전 전용.

## 같이 외울 것
- Snow를 고르는 조건: 네트워크가 없거나 너무 느려서 온라인 전송이 몇 주~몇 달 걸릴 때. 1Gbps면 50TB ≈ 5일이라 온라인으로 충분.
- DataSync: 에이전트, NFS/SMB/HDFS → S3·EFS·FSx, 변경분만 복사, 암호화·무결성 검증, 스케줄.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain3-high-performing-architectures.md#hp-storage)
