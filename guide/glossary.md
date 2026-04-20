---
title: "용어 사전"
category: guide
created: YYYY-MM-DD
updated: YYYY-MM-DD
author: ""
status: draft
---

# 용어 사전

이 문서에서 자주 사용되는 용어를 정리합니다.

---

### ADR (Architecture Decision Record)

중요한 기술 결정의 이유와 배경을 기록하는 문서. `decisions/` 폴더에 보관. [ADR 가이드](../decisions/README.md) 참고.

---

### Frontmatter

마크다운 파일 맨 위에 `---`로 감싸진 YAML 형식의 메타데이터. 제목, 날짜, 작성자, 카테고리 등을 기록.

```yaml
---
title: "문서 제목"
category: engineering
created: 2026-01-01
author: "작성자"
status: draft
---
```

---

### Kebab-case

단어를 하이픈(-)으로 연결하는 명명 규칙. 이 저장소의 모든 파일명에 적용.

- ✅ `my-document.md`
- ❌ `my_document.md`, `MyDocument.md`

---

### PR (Pull Request)

코드나 문서 변경을 검토받기 위해 올리는 요청. `main` 브랜치에는 반드시 PR을 통해서만 반영.

---

(프로젝트에 맞는 용어를 여기에 추가하세요)
