---
title: "ADR-{NNN}: {제목}"
category: engineering
created: YYYY-MM-DD
updated: YYYY-MM-DD
author: "{작성자}"
status: draft | proposed | accepted | deprecated | superseded
---

# ADR-{NNN}: {제목}

## 상태
{Draft | Proposed | Accepted | Deprecated | Superseded by ADR-XXX}

## 맥락
어떤 문제를 해결해야 하는지, 배경은 무엇인지 설명한다.

## 결정
무엇을 결정했는지 명확하게 서술한다.

## 대안
검토했으나 채택하지 않은 대안들을 나열한다.

### 대안 1: {이름}
- 장점: ...
- 단점: ...
- 미채택 사유: ...

## 결과
이 결정으로 인해 예상되는 영향과 결과를 서술한다.

## 관련 문서
- {관련 문서 링크}

---

# 작성 예시: ADR-001

아래는 실제 ADR을 작성한 예시입니다. 위 양식을 복사한 뒤 이 예시를 참고하여 작성하세요.

---

```markdown
---
title: "ADR-001: 문서 플랫폼 선정"
category: engineering
created: 2026-03-03
updated: 2026-03-03
author: "홍길동"
status: accepted
---

# ADR-001: 문서 플랫폼 선정

## 상태
Accepted

## 맥락
얼추마당 팀의 문서가 Notion, Google Docs, 개인 메모 등 여러 곳에 흩어져 있어
찾기 어렵고 버전 관리가 되지 않는 문제가 있었다. 하나의 공식 문서 플랫폼을
선정하여 모든 문서를 통합 관리할 필요가 있었다.

## 결정
GitHub 레포지토리에 Markdown 파일로 문서를 관리한다.

## 대안

### 대안 1: Notion
- 장점: 편집이 쉽고, 비개발자도 익숙하다
- 단점: Git 기반 버전 관리 불가, 내보내기 제한, 유료 플랜 필요
- 미채택 사유: 코드와 문서를 같은 워크플로우로 관리하고 싶었다

### 대안 2: Confluence
- 장점: 기업용 위키 기능이 풍부하다
- 단점: 비용이 높고, 소규모 팀에 과한 기능이 많다
- 미채택 사유: 팀 규모 대비 비용 효율이 낮다

### 대안 3: GitHub Wiki
- 장점: GitHub에 내장되어 있어 별도 설정이 필요 없다
- 단점: PR 기반 리뷰 불가, 구조화하기 어렵다
- 미채택 사유: 문서 변경도 코드처럼 PR 리뷰를 거치고 싶었다

## 결과
- 모든 문서가 eolchu-docs 레포지토리에서 통합 관리된다
- PR을 통한 리뷰 프로세스로 문서 품질이 보장된다
- Claude Code를 활용한 문서 자동화가 가능해진다
- 비개발자의 직접 편집은 다소 불편할 수 있으나, Claude Code와
  도구 사용 가이드로 보완한다

## 관련 문서
- [도구 사용 가이드](../guide/tool-usage-guide.md)
- [시작하기](../onboarding/getting-started.md)
```
