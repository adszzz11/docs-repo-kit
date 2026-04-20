# create-doc

새 문서를 표준 템플릿으로 생성한다.

## Trigger
다음 상황에서 이 스킬을 사용:
- "문서 생성", "문서 만들어", "doc 생성"
- "새 문서", "new doc"
- "{카테고리}에 {제목} 문서 추가"

## Instructions

### 실행 순서

1. **카테고리 확인**
   사용자가 지정하지 않으면 내용에 따라 결정:
   - 제품 기능/사용자 가이드 → `product/`
   - 아키텍처/API/개발 → `engineering/`
   - 런북/컴플라이언스 → `operations/`
   - 신규 멤버 안내 → `onboarding/`
   - 회의록 → `meeting-notes/`
   - 의사결정 기록 → `decisions/`

2. **파일명 결정**
   - kebab-case 사용
   - 미팅 노트: `{YYYY-MM-DD}-{topic}.md`
   - ADR: `{NNN}-{topic}.md` (기존 ADR 다음 번호)

3. **문서 생성**
   CLAUDE.md의 frontmatter 규칙을 따라 작성:
   ```yaml
   ---
   title: "{제목}"
   category: {category}
   created: {today}
   updated: {today}
   author: "{author}"
   status: draft
   ---
   ```

4. **관련 Linear 이슈 연동** (선택)
   - 관련 이슈가 있으면 frontmatter에 `linear-issue` 추가
   - Linear 이슈에 문서 링크 코멘트 추가

5. **결과 보고**
   - 생성된 파일 경로
   - 다음 단계 안내 (내용 작성, 리뷰 요청 등)
