# [도메인 3] iSCSI = Volume Gateway, 전체 로컬 = 저장 모드

- 날짜: 2026-12-12
- 출처: #4 개념확인문제 C04-11
- 도메인 / Task: 3 / 3.1
- 다시 맞혔나: ☑ 1회 (2026-12-16 #5 섞인 문제 M05-02) ☐ 2회

## 문제
온프레미스 애플리케이션이 iSCSI 볼륨의 전체 데이터에 낮은 지연 시간으로 접근해야 하고, 데이터는 AWS에 비동기로 백업되어야 한다. 알맞은 것은?
- A. Volume Gateway 저장(Stored) 모드
- B. Volume Gateway 캐시(Cached) 모드
- C. S3 File Gateway
- D. Tape Gateway

## 내 답 / 정답
- 내 답: C (S3 File Gateway)
- 정답: A (Volume Gateway 저장(Stored) 모드)

## 왜 틀렸나
키워드 놓침: 'iSCSI'가 블록 프로토콜이라는 단서를 못 봄. 게이트웨이 종류를 프로토콜로 구분하지 않음.

## 핵심 정리 (한 줄)
- 프로토콜로 먼저 가르기: NFS/SMB → File Gateway, iSCSI → Volume Gateway, VTL(테이프) → Tape Gateway.

## 같이 외울 것
- Volume Gateway 모드 = 원본이 어디 있나. 저장 모드 = 원본 전체 로컬 + AWS에 EBS 스냅샷 백업 / 캐시 모드 = 원본 S3 + 자주 쓰는 것만 로컬 캐시.
- 블록 볼륨은 AWS가 안의 파일을 모름(S3에서 파일 단위로 안 보임). 파일을 S3 객체로 보고 Athena 분석하려면 S3 File Gateway.
- Storage Gateway는 '옮기는' 도구가 아니라 '계속 연결해서 쓰는' 도구. 옮기기 = DataSync.

## 다시 틀린 기록
- 2026-12-14 #5 시작 복습 R05-02: 'iSCSI + 원본 S3 + 자주 쓰는 것만 로컬'에서 'S3'라는 단어에 끌려 S3 File Gateway를 고름. 프로토콜(iSCSI)부터 보면 Volume Gateway, 원본 S3 = 캐시 모드. 2026-12-16 섞인 문제(M05-02, 저장 모드)는 맞힘.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain3-high-performing-architectures.md#hp-storage)
