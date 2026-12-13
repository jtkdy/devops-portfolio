# 정상윤 | 인프라, DevOps 엔지니어

IBM Power 물리 서버부터 AWS EKS, ECS까지 운영하며 남긴 작업 기록
문서마다 배경, 접근(버린 방법 포함), 구현, 결과, 회고 순서로 정리

요약본: [포트폴리오 PDF (8장)](<포트폴리오_정상윤.pdf>), 제주항공 EKS 운영, RDS Proxy, CDN 이관, TelePIX Terraform, 모니터링, 개발자 포탈

## 경력

| 기간 | 소속 | 한 줄 요약 | 문서 |
|---|---|---|---|
| 2026.02 - 2026.09 | TelePIX | AWS, 온프렘 인프라 운영, Terraform 관리, 보안 모니터링, 사내 개발자 포탈 구축 | [TelePIX](<TelePIX/00-index.md>) |
| 2021.07 - 2025.06 | AK아이에스 (제주항공 상주) | 하이브리드 인프라(vSphere, Nutanix + AWS) 운영, EKS, 미들웨어 전환, 비용 절감, 이벤트 트래픽 대응 | [제주항공](<제주항공/00-index.md>) |
| 2016.06 - 2021.07 | IBM KTS | 금융, 공공 고객사 IBM Power 서버 기술지원, IDC 이전, 신규 서버 구축 | [IBM KTS](<IBM KTS/00-index.md>) |

## 먼저 보면 좋은 문서

수치로 결과가 남은 작업 위주로 골랐음

### 제주항공

| 문서 | 무엇을 했나 | 결과 |
|---|---|---|
| [EKS 관리형 노드그룹 최적화](<제주항공/03-EKS 관리형 노드그룹 최적화.md>) | 노드그룹 재설계, EKS 1.32 Blue/Green 신규 클러스터 전환 | 노드그룹 19개 → 5개, 유휴 리소스 60%대 → 10%대, 팀 전체 월평균 약 2,500만원 절감 |
| [CDN 서비스 이관 (Akamai to CloudFront)](<제주항공/04-CDN 서비스 이관 (Akamai to CloudFront).md>) | 정적 콘텐츠 도메인을 가중치 라우팅으로 단계 전환 | 월 운영 비용 약 15% 절감, 무중단 전환, Cache Hit Ratio 약 89% 유지 |
| [대량 트래픽 DB 커넥션 고갈 대응](<제주항공/06-대량 트래픽 DB 커넥션 고갈 대응.md>) | 이벤트 트래픽 폭증 시 DB 커넥션 고갈, RDS Proxy 적용 | 이후 대용량 트래픽 이벤트에서 중단 미발생 |
| [찜 이벤트 대응](<제주항공/09-찜이벤트 대응.md>) | 7개 업무 영역 지연, Error 트랜잭션을 APM으로 추적 | 공통 원인을 외부 API 응답 지연으로 특정 |
| [미들웨어 플랫폼 전환 (JEUS to LENA)](<제주항공/02-미들웨어 플랫폼 전환 (JEUS to LENA).md>) | 지원 종료(EOS) WAS 교체, 팀 단위 전환 | 17개월간 30개 이상 시스템 전환 완료 |
| [통합로그 ELK 플랫폼 구축](<제주항공/15-통합로그 ELK 플랫폼 구축.md>) | Elasticsearch Hot-Warm-Cold 구성, EKS 로그 수집 | 항공 예약 시스템 로그 일 300-400GB 단일 화면 조회 |

### TelePIX

| 문서 | 무엇을 했나 | 결과 |
|---|---|---|
| [IAM 액세스키 탈취 사고 대응과 CSPM 도입](<TelePIX/00. projects/IAM 액세스키 탈취 사고 대응과 CSPM 도입.md>) | GuardDuty 탐지 사고 대응 후 Prowler Self-Hosted 구축 | 최초 스캔에서 Critical 33건 포함 FAIL 1,838건 확인, 매일 계정 전체 스캔 |
| [홈페이지 임시서버 크립토재킹 사고](<TelePIX/03. incidents/홈페이지 임시서버 크립토재킹 사고.md>) | OOM kill, DNS 쿼리, 프로세스 로그를 시간순으로 재구성 | 4회 다운(최대 49초) 원인을 크립토재킹 자원 고갈로 규명 |
| [사내 개발자 포탈 구축](<TelePIX/04. 개발자 포탈/01-사내 개발자 포탈 구축.md>) | 배포 승인, 서버 접근, 보안 점검, 서비스 상태, 장애 이력을 한 화면으로 통합 | 도메인 5개 통합, 역할 4개 분리, 운영 중 사고 3종(스키마 장애, 시크릿 노출, SSO 연동) 원인 정리 |
| [GPU 딥러닝 서빙 마이그레이션](<TelePIX/00. projects/GPU 딥러닝 서빙 마이그레이션.md>) | 온프렘 GPU 추론 서비스를 ECS로 이관 | 3개 서비스 ECS 운영 전환, 전환 확인 전까지 온프렘 병행 유지 |
| [핵심 서비스 Alert 설계](<TelePIX/05. monitoring/05-핵심 서비스 CloudWatch-Grafana Alert 설계.md>) | ECS, ALB, RDS, Redis 대시보드와 Alert Rule 구성 | Alert Rule 약 26개 운영, Slack 알림 |
| [KISA OS 보안취약점 조치](<TelePIX/02. security/OS 보안조치/00-KISA OS 보안취약점 조치 개요.md>) | 점검, 조치, 검증 3단계 스크립트 작성 | OS 3종(Ubuntu, AL2023, Rocky 9)에 U-01~U-67 전 항목 적용 |

## 다룬 기술

| 영역 | 기술 |
|---|---|
| 클라우드, 컨테이너 | AWS(EKS, ECS, EC2, RDS, CloudFront, ALB, IAM), Kubernetes, Docker |
| IaC, CI/CD | Terraform, Jenkins, GitLab, Bitbucket Pipelines, Nexus |
| 모니터링, 로그 | Grafana, CloudWatch, Loki, ELK, Sentry, LENA/TunA APM |
| 보안 | Prowler, Wazuh, Suricata, GuardDuty, IAM Roles Anywhere, ISMS 인증심사 대응 |
| 온프레미스 | vSphere, Nutanix AHV, IBM Power(AIX, VIOS, HACMP), NetWorker, MikroTik |

## 전체 문서

| 폴더 | 구성 | 건수 |
|---|---|---|
| [`제주항공/`](<제주항공/00-index.md>) | 시간순 번호 문서 | 16건 |
| [`TelePIX/`](<TelePIX/00-index.md>) | 기술 도메인별 폴더 | 49건 |
| [`IBM KTS/`](<IBM KTS/00-index.md>) | 고객사별 프로젝트 | 5건 |

TelePIX 도메인별 구성

- [`01. infra`](<TelePIX/01. infra/00-index.md>): Terraform 모노레포 관리, 비용 태깅, AWS, 온프렘, 네트워크 작업 (16건)
- [`02. security`](<TelePIX/02. security/00-index.md>): OS 보안취약점 조치, 네트워크 IDS, IAM Roles Anywhere, Wazuh, Prowler (14건)
- [`03. incidents`](<TelePIX/03. incidents/00-index.md>): 장애, 보안사고 대응 기록 (4건)
- [`04. 개발자 포탈`](<TelePIX/04. 개발자 포탈/00-index.md>): 사내 개발자 포탈 구축 시리즈 (7건)
- [`05. monitoring`](<TelePIX/05. monitoring/00-index.md>): Grafana 기반 모니터링, 비용, Alert 구축 시리즈 (8건)
- [`00. projects`](<TelePIX/00. projects/00-index.md>): 여러 도메인에 걸친 작업을 프로젝트 단위로 묶은 목차, 링크만 모음 (3건)

## 읽는 법

Obsidian vault로 작성한 저장소
GitHub 웹에서는 문서 안의 `[[문서명]]` 링크가 동작하지 않음 → 이 README 표나 각 폴더의 `00-index.md`에서 문서를 직접 열면 됨
회사명은 그대로 쓰고, IP, 계정 ID, 리소스명 같은 내부 정보는 마스킹하거나 용도명으로 바꿔 적었음
