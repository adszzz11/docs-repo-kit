# {PROJECT_NAME} Documentation

## Project Overview
{PROJECT_NAME}의 공식 문서 레포지토리. 모든 프로젝트 문서를 관리한다.

## Tools & Integrations
- **{ISSUE_TRACKER}**: {PROJECT_NAME} 팀 — 이슈 트래킹, 프로젝트/이니셔티브 관리
- **GitHub**: {GITHUB_ORG}/{GITHUB_REPO} — 문서 버전 관리, PR 리뷰
- **{CHAT_TOOL}**: 팀 커뮤니케이션, 알림

## Conventions

### Language
- 문서는 {LANGUAGE}로 작성. 기술 용어는 원문 유지
- 코드, CLI 명령어, 파일 경로는 영어 그대로 사용
- Claude와의 대화는 항상 {LANGUAGE}

### File Naming
- 모든 파일명은 kebab-case: `my-document.md`
- 미팅 노트는 날짜 접두사: `2026-03-03-weekly-sync.md`
- ADR은 번호 접두사: `001-choose-docs-platform.md`

### Frontmatter
모든 문서에 YAML frontmatter를 포함:
```yaml
---
title: "문서 제목"
category: {CATEGORIES}
created: 2026-03-03
updated: 2026-03-03
author: "작성자"
status: draft | review | published
---
```

### Git Workflow
- `main` 브랜치는 보호됨 — PR을 통해서만 머지
- 브랜치 네이밍: `docs/{category}/{short-description}`
- 커밋 메시지: `docs({category}): {description}` (예: `docs(engineering): add API architecture overview`)

## Key References
- GitHub: https://github.com/{GITHUB_ORG}/{GITHUB_REPO}
