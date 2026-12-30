# kubernetes-knowledgebase

Kubernetes 공식 페이지(kubernetes.io 문서)와 회사 Confluence를 조회해서, **고객용**과 **사내용**으로 제공하는 지식공유 페이지를 만드는 프로젝트.

- 소유/프로필: company / k8s-app
- 상태: 신규. 요구사항·아키텍처 기획 전 단계이며 소스 코드는 아직 없다.

## 개요
| 구분 | 내용 |
|---|---|
| 데이터 출처 | kubernetes.io 공식 문서(CC BY 4.0), 회사 Confluence(읽기 전용 조회) |
| 제공 대상 | 고객 공개본, 사내본 — 공개 범위 태깅으로 분리 |
| 배포 | Helm 차트 `deploy/helm/kubernetes-knowledgebase` 예정(/ai 공통 차트 골격 기반) |

설계 결정(수집 방식, 색인·검색, 공개 범위 분리, 갱신 주기, 스택)은 [docs/STATUS.md](docs/STATUS.md)의 "다음"에서 진행한다.

## 개발 규칙
- 프로젝트 규칙: [AGENTS.md](AGENTS.md)
- 현재 상태·다음 작업: [docs/STATUS.md](docs/STATUS.md)
- /ai 공통 규칙: `/ai/CLAUDE.md`
