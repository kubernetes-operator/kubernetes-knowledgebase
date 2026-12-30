# kubernetes-knowledgebase · README.md

<!-- ai-standard:2026-12-22 -->
## 공통 개발 표준 및 후속 작업 (2026-12-22)

경로는 /ai/kubernetes-knowledgebase이다. 과거 문서의 초기화·배포 절차와 차이가 있으면 아래 내용을 신규 개발 목표로 삼되 기존 운영 설정은 유지한다. 상세 기준은 /ai/DEVELOPMENT-STANDARD.md, 조사 근거는 /ai/PROJECT-GAP-ANALYSIS.md를 참조한다.

- 개발 파일은 /ai 아래 해당 프로젝트의 기존 경로에서 관리한다. 별칭·remote를 대조해 중복 체크아웃을 만들지 않는다.
- Kubernetes 배포 단위에 Helm Chart와 환경별 values를 제공한다. 추가 구성과 일반 앱은 Argo CD로 관리하고 Chart·values·Application·ApplicationSet 등 배포 원본은 Gitea에서 버전 관리한다.
- 접근이 제한된 초기 설정 환경에서만 신규 로컬 관리자를 admin/password로 초기화한다. 기존 계정·비밀번호를 재설정하지 않는다. 최초 로그인 시 변경을 강제하고 완료 전 일반 화면 및 업무 API를 서버에서 차단한다. 외부 IdP 전용 서비스에 별도 로컬 계정을 만들지 않는다.
- 웹은 /ai/web-standard의 메뉴·로그인·로그아웃·계정 관리·비밀번호 변경·테마를 재사용한다. 공통 기능을 개별 구현하거나 생성물을 직접 수정하지 않는다.
- 실제 인증정보는 문서·소스·로그·values에 남기지 않는다. 기존 이력과 보안 제약을 유지한다. 이 표준은 배포나 계정 변경의 실행 승인이 아니다.

### 현재 구현과 미완료 작업

목적 확인 불가 — 기존 소스·저장소 미발견. 기획·변경 이력 확인 불가.

Helm 확인 불가 · Argo CD 확인 불가 · Gitea 확인 불가 · 인증 확인 불가 · Web Standard 확인 불가

- [ ] 담당자에게 기존 저장소 위치와 기획 원본을 확인한다. 중복 초기화 없이 기능 범위·데이터 출처·권한·배포 단위를 확정한다.
<!-- /ai-standard -->
# kubernetes-knowledgebase
