# STATUS — kubernetes-knowledgebase
갱신: 2026-12-30 · 역할: integrator · 브랜치: feature/standardize-2026-12

## 현재
- 신규 프로젝트. 목적 확정(사용자 2026-12-30): kubernetes.io 문서와 회사 Confluence를 조회해 고객용·사내용 지식공유 페이지 제공. 소스 코드 없음.

## 다음
- [ ] 요구사항·아키텍처 기획: 데이터 수집 방식(kubernetes.io 문서 소스 vs 웹 수집, Confluence 커넥터/API 읽기 전용), 색인·검색, 공개 범위 분리(태깅·필터·별도 빌드), 갱신 주기
- [ ] 스택 결정과 `/ai/projects.yaml`의 stack·`commands.check` 등록
- [ ] Helm 차트 골격 `deploy/helm/kubernetes-knowledgebase` 작성(/ai/templates/helm-chart 기반, values.yaml·values-lab.yaml) — hub check 오류
- [ ] web-standard(메뉴·로그인·계정·테마) 적용 여부 결정 — 사내본 인증 방식(IdP 전용 여부)과 함께
- [ ] AGENTS.md 불변조건 초안 확정(공개 범위 태그 체계, 라이선스 표기 형식)

## 막힘
- 없음

## 최근 검증
- 2026-12-30 표준 정규화 시점 — 코드 없음, `commands.check` 미정 → NOT RUN
- 2026-12-30 `/ai/scripts/hub check kubernetes-knowledgebase --at <worktree>` → 문서 오류 0, Helm 차트 없음 1(이번 범위 아님)
