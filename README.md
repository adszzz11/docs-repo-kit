# docs-repo-kit

팀 문서 저장소를 빠르게 구축하기 위한 스타터 킷.

실제 프로젝트(얼추마당)에서 운영하며 검증한 구조·컨벤션·자동화를 추출해 일반화했습니다.

---

## 포함된 것

| 카테고리 | 내용 |
|---|---|
| **디렉터리 구조** | 팀 규모와 역할에 맞는 폴더 체계 |
| **Claude Code 자동화** | 문서 작성·검토·구조 점검 에이전트 + 스킬 4종 |
| **CI/CD** | 마크다운 린트 + frontmatter 검증 GitHub Actions |
| **템플릿** | ADR(의사결정 기록), 미팅 노트, 이슈 요청, 경쟁 분석 |
| **컨벤션** | 파일 네이밍, frontmatter 스키마, Git 워크플로우 |
| **온보딩** | 새 팀원이 첫 날 읽는 가이드 뼈대 |

---

## 빠른 시작

### 1. 이 레포를 템플릿으로 사용

```bash
# 새 프로젝트용 레포 생성
gh repo create my-org/my-docs --template adszzz11/docs-repo-kit --private
git clone https://github.com/my-org/my-docs.git
cd my-docs
```

### 2. 프로젝트에 맞게 커스터마이징

```bash
# CLAUDE.md에서 프로젝트 정보 수정
vi CLAUDE.md  # {PROJECT_NAME}, {GITHUB_ORG} 등 플레이스홀더 교체

# 디렉터리 구조를 팀에 맞게 조정 (SETUP.md 참고)
```

### 3. 커스터마이징 가이드 확인

[SETUP.md](SETUP.md)에 플레이스홀더 목록과 커스터마이징 단계가 정리되어 있습니다.

---

## 디렉터리 구조

```
docs-repo-kit/
├── .claude/                    # Claude Code 자동화
│   ├── agents/                 # AI 에이전트 (문서 작성·검토·구조 점검)
│   ├── skills/                 # AI 스킬 (문서 생성·릴리즈 노트·주간 보고)
│   └── settings.json           # 권한 설정
├── .github/                    # GitHub 자동화
│   ├── workflows/              # CI (마크다운 린트 + frontmatter 검증)
│   └── ISSUE_TEMPLATE/         # 문서 요청 이슈 템플릿
├── decisions/                  # ADR (의사결정 기록)
├── meeting-notes/              # 미팅 노트
│   └── templates/              # 미팅 노트 양식
├── guide/                      # 팀 가이드 (용어 사전, 도구 사용법)
├── onboarding/                 # 온보딩 문서
├── assets/                     # 이미지·다이어그램
├── templates/                  # 재사용 가능한 문서 템플릿
│   └── competitive-analysis/   # 경쟁 서비스 분석 프레임워크
├── CLAUDE.md                   # 컨벤션 + AI 지시 (수정 필요)
├── SETUP.md                    # 커스터마이징 가이드
├── .markdownlint.json          # 마크다운 린트 설정
└── .gitignore
```

---

## 검증 이력

이 킷의 모든 패턴은 다음 실무 프로젝트에서 운영·검증되었습니다:

- **얼추마당 docs** — 6명 팀, 3개월 운영
  - 경쟁 분석 5건 (Luma, Festa, 온오프믹스, 소모임, 문토)
  - 아키텍처 설계 문서 1건
  - 미팅 노트 5건
  - ADR 워크플로우 운영
  - Claude Code 에이전트·스킬 기반 문서 자동화

---

## 주요 컨벤션

### 파일 네이밍
- 모든 파일명은 **kebab-case**: `my-document.md`
- 미팅 노트는 날짜 접두사: `2026-03-03-weekly-sync.md`
- ADR은 번호 접두사: `001-choose-docs-platform.md`

### Frontmatter
```yaml
---
title: "문서 제목"
category: product | engineering | operations | onboarding
created: 2026-03-03
updated: 2026-03-03
author: "작성자"
status: draft | review | published
---
```

### Git 워크플로우
- `main` 브랜치는 보호됨 — PR을 통해서만 머지
- 브랜치 네이밍: `docs/{category}/{short-description}`
- 커밋 메시지: `docs({category}): {description}`

---

## Claude Code 자동화

### 에이전트

| 이름 | 역할 |
|---|---|
| `docs-writer` | 컨벤션에 맞는 문서 작성 |
| `reviewer` | 5가지 기준으로 문서 품질 검토 (A~D 등급) |
| `folder-organizer` | 파일 네이밍·위치·frontmatter 일괄 점검 |

### 스킬

| 명령어 | 역할 |
|---|---|
| `/create-doc` | 새 문서를 컨벤션에 맞게 자동 생성 |
| `/release-notes` | 최근 변경사항을 릴리즈 노트로 정리 |
| `/weekly-report` | 주간 보고서 자동 생성 |

---

## 라이선스

MIT

> hermes-task 자동 워크플로우 e2e 검증 (2026-06-07)
