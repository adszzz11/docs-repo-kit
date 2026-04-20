# 커스터마이징 가이드

이 스타터 킷을 프로젝트에 맞게 설정하는 방법.

---

## 1. 플레이스홀더 교체

`CLAUDE.md`에서 다음 플레이스홀더를 프로젝트 정보로 교체:

| 플레이스홀더 | 설명 | 예시 |
|---|---|---|
| `{PROJECT_NAME}` | 프로젝트·팀 이름 | `얼추마당`, `MyProject` |
| `{GITHUB_ORG}` | GitHub 조직 또는 사용자 | `eolchumadang`, `my-org` |
| `{GITHUB_REPO}` | GitHub 레포 이름 | `eolchu-docs`, `my-docs` |
| `{ISSUE_TRACKER}` | 이슈 트래커 이름 | `Linear`, `Jira`, `GitHub Issues` |
| `{CHAT_TOOL}` | 팀 채팅 도구 | `Discord`, `Slack`, `Teams` |
| `{LANGUAGE}` | 문서 작성 언어 | `한국어`, `English`, `日本語` |
| `{CATEGORIES}` | frontmatter 카테고리 목록 | `product \| engineering \| operations` |

---

## 2. 디렉터리 구조 선택

### 옵션 A: 소규모 팀 (2~5명)

```
{GITHUB_REPO}/
├── docs/                 # 모든 문서
│   ├── product/
│   ├── engineering/
│   └── operations/
├── meeting-notes/
├── decisions/
└── onboarding/
```

### 옵션 B: 중규모 팀 (5~15명, 역할 분리)

```
{GITHUB_REPO}/
├── business/             # 비즈니스 팀
│   ├── product/
│   └── community/
├── dev/                  # 엔지니어링 팀
│   ├── backend/
│   ├── frontend/
│   ├── app/
│   └── infra/
├── meeting-notes/
├── decisions/
└── onboarding/
```

### 옵션 C: 커스텀

CLAUDE.md의 `{CATEGORIES}`를 디렉터리 구조와 일치시키세요.

---

## 3. Claude Code 에이전트·스킬 설정

### 에이전트 (`.claude/agents/`)

| 파일 | 상태 | 수정 필요 여부 |
|---|---|---|
| `docs-writer.md` | 그대로 사용 가능 | 카테고리 이름만 업데이트 |
| `reviewer.md` | 그대로 사용 가능 | 수정 불필요 |
| `folder-organizer.md` | 그대로 사용 가능 | 수정 불필요 |

### 스킬 (`.claude/skills/`)

| 파일 | 상태 | 수정 필요 여부 |
|---|---|---|
| `create-doc.md` | 그대로 사용 가능 | 카테고리 이름만 업데이트 |
| `weekly-report.md` | 그대로 사용 가능 | 수정 불필요 |
| `release-notes.md` | 그대로 사용 가능 | 이슈 트래커 연동 시 수정 |

### 이슈 트래커 연동 (선택)

이슈 트래커(Linear, Jira 등)를 연동하려면:

1. `.mcp.json`에 MCP 서버 설정 추가
2. 해당 트래커용 `sync-{tool}.md` 스킬 작성
3. `CLAUDE.md`에 연동 정보 추가

---

## 4. GitHub 자동화

### CI 워크플로우 (`.github/workflows/docs-lint.yml`)

- **그대로 사용 가능**
- PR 시 마크다운 린트 + frontmatter 검증 자동 실행
- `.markdownlint.json` 설정도 그대로 사용 가능

### 이슈 템플릿 (`.github/ISSUE_TEMPLATE/doc-request.yml`)

- 카테고리 드롭다운의 옵션을 프로젝트에 맞게 수정
- 라벨을 프로젝트에 맞게 수정

---

## 5. 온보딩 문서 작성

`onboarding/getting-started.md`를 프로젝트에 맞게 수정:

1. 필요 도구 셋업 절차 작성
2. 디렉터리 구조 설명 업데이트
3. 팀 연락처·채널 정보 추가

---

## 6. 삭제해도 되는 파일

| 파일 | 삭제 조건 |
|---|---|
| `SETUP.md` | 커스터마이징 완료 후 |
| `templates/competitive-analysis/` | 경쟁 분석 불필요 시 |
| `.claude/` 전체 | Claude Code 미사용 시 |

---

## 7. 체크리스트

- [ ] `CLAUDE.md` 플레이스홀더 모두 교체
- [ ] 디렉터리 구조 선택 및 생성
- [ ] `onboarding/getting-started.md` 프로젝트 맞춤 수정
- [ ] GitHub 이슈 템플릿 카테고리 수정
- [ ] 첫 ADR 작성 (예: `001-choose-docs-platform.md`)
- [ ] 팀원에게 공유 및 온보딩 진행
