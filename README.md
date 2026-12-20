# AWS Certified Solutions Architect – Associate (SAA-C03) 공부 기록

## 🎉 합격 (2026-12-20)

<p align="center">
  <a href="https://www.credly.com/badges/5658f061-225a-40e5-9523-0c6db778f324/public_url"><img src="certification/aws-certified-solutions-architect-associate-badge.png" alt="AWS Certified Solutions Architect – Associate 배지" width="160"></a>
</p>

| 항목 | 결과 |
|---|---|
| 시험 | AWS Certified Solutions Architect – Associate (SAA-C03) |
| 응시일 | 2026-12-20 |
| 인증서 | [certification/AWS-Certified-Solutions-Architect-Associate-certificate.pdf](certification/AWS-Certified-Solutions-Architect-Associate-certificate.pdf) |
| 유효 기간 | 2026-12-20 ~ 2029-12-20 |
| Credly 배지 | [Credly에서 검증하기](https://www.credly.com/badges/5658f061-225a-40e5-9523-0c6db778f324/public_url) |

- 시험일: **2026-12-20 (일)** (한국어 응시)
- 기간: 2026-12-07 ~ 12-19, 8회, 월·화·목·토 3시간
- 회차 구성: 매 회차 = **개념 설명 + 개념확인문제 + 실전문제** 세트, 모의고사 회차는 문제만
- 전체 계획: [study-plan.md](study-plan.md) · 시험 개요: [exam-overview.md](exam-overview.md)
- 이어서 볼 시험: [DVA-C03 공부 레포](https://github.com/psh0706/aws-developer-study) (12/30). 1~7회차 중 DVA와 겹치는 서비스(IAM, S3, DB, 서버리스·KMS)는 여기서 기초를 다집니다.

## 폴더 구조

```
aws-saa-study/
├── README.md               ← 지금 보는 파일 (진행 현황)
├── exam-overview.md        ← 시험 개요, 도메인·Task 목록
├── study-plan.md           ← 회차별 계획 (체크리스트)
├── resources.md            ← 추천 자료, 시험 팁
├── notes/                  ← 도메인별 개념 정리 (Task별 섹션, HTML 앵커)
│   ├── domain1-secure-architectures.md
│   ├── domain2-resilient-architectures.md
│   ├── domain3-high-performing-architectures.md
│   └── domain4-cost-optimized-architectures.md
├── daily/                  ← 회차 기록 (1회차 1파일)
│   └── 2026-12-07-s01.md …
├── questions/
│   ├── concept/            ← 개념확인문제 (C회차-번호)
│   ├── practice/           ← 실전문제 (P회차-번호)
│   └── mock/               ← 모의고사 (문제만, M회-번호)
├── wrong-answers/          ← 오답노트 (틀린 문제 1개 = 1파일)
│   └── README.md           ← 오답 목록 (notes 앵커 링크)
└── templates/              ← 새 파일 만들 때 복사
    ├── session-log.md
    ├── concept-question.md
    ├── practice-question.md
    └── wrong-answer.md
```

## 사용법

1. 회차 시작: `daily/` 에서 오늘 파일을 열고 계획을 확인합니다.
2. 개념 설명을 듣고 `notes/` 해당 섹션에 내 말로 정리합니다.
3. `questions/concept/` → `questions/practice/` 순서로 5~6문제씩 풉니다.
4. 틀린 문제는 `templates/wrong-answer.md` 를 복사해 `wrong-answers/` 에 저장하고, 목록과 notes **관련 오답**에 링크를 겁니다.
5. 회차 끝: `study-plan.md` 와 아래 표의 체크를 채웁니다.

## 진행 현황

| 회차 | 날짜 | 주제 | 완료 |
|---|---|---|---|
| #1 | 12/07 (월) | IAM 심화 + 진단 퀴즈 | ☑ [기록](daily/2026-12-07-s01.md) |
| #2 | 12/08 (화) | VPC 설계 | ☑ [기록](daily/2026-12-08-s02.md) |
| #3 | 12/10 (목) | EC2·Auto Scaling·ELB·Route 53 | ☑ [기록](daily/2026-12-10-s03.md) |
| #4 | 12/12 (토) | S3·EBS·EFS·FSx | ☑ [기록](daily/2026-12-12-s04.md) |
| #5 | 12/14 (월)~12/16 (수) | RDS·Aurora·DynamoDB·ElastiCache | ☑ [기록](daily/2026-12-14-s05.md) |
| #6 | 12/16 (수)~12/17 (목) | SQS·SNS·Lambda·API Gateway·KMS | ☑ [기록](daily/2026-12-15-s06.md) |
| #7 | 12/19 (토) | 보안·DR·마이그레이션·비용 | ☑ [기록](daily/2026-12-17-s07.md) |
| #8 | 12/19 (토) | 모의고사 65문항 + 약점 재시험 | ☑ [기록](daily/2026-12-19-s08.md) |
