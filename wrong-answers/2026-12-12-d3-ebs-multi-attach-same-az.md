# [도메인 3] EBS를 다른 AZ로 = 스냅샷 (Multi-Attach는 같은 AZ만)

- 날짜: 2026-12-12
- 출처: #4 실전문제 P04-09
- 도메인 / Task: 3 / 3.1
- 다시 맞혔나: ☐ 1회 ☐ 2회

## 문제
ap-northeast-2a의 EC2에 붙어 있는 EBS 볼륨의 데이터를 ap-northeast-2c에 새로 만든 EC2에서 사용해야 한다. 올바른 방법은?
- A. 볼륨을 분리(detach)한 뒤 2c의 EC2에 바로 연결(attach)한다
- B. 볼륨의 스냅샷을 만들고, 그 스냅샷으로 2c에 새 볼륨을 만들어 연결한다
- C. EBS Multi-Attach를 켜서 두 EC2에 동시에 연결한다
- D. 데이터를 인스턴스 스토어로 옮긴 뒤 인스턴스 스토어를 2c로 이동한다

## 내 답 / 정답
- 내 답: C (EBS Multi-Attach를 켜서 두 EC2에 동시에 연결한다)
- 정답: B (볼륨의 스냅샷을 만들고, 그 스냅샷으로 2c에 새 볼륨을 만들어 연결한다)

## 왜 틀렸나
헷갈린 기능: Multi-Attach를 '여러 EC2에 붙이기 = AZ도 넘을 수 있음'으로 이해함.

## 핵심 정리 (한 줄)
- EBS는 AZ에 묶인 외장하드. AZ(또는 리전)를 넘으려면 반드시 스냅샷 → 대상 AZ에 새 볼륨.

## 같이 외울 것
- Multi-Attach = 같은 AZ 안에서만, io1/io2만. 보기에 Multi-Attach가 나오면 '같은 AZ인가'부터 확인.
- 스냅샷은 S3에 증분 저장돼 AZ에 묶이지 않음. 다른 리전은 스냅샷 복사. 암호화 안 된 볼륨 암호화도 스냅샷 복사로.

---
📖 개념 다시 보기: [notes 섹션](../notes/domain3-high-performing-architectures.md#hp-storage)
