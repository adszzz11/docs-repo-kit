# release-notes

Linear 이슈 기반으로 릴리즈 노트를 생성한다.

## Trigger
다음 상황에서 이 스킬을 사용:
- "릴리즈 노트", "release notes"
- "배포 내역", "변경 사항 정리"
- "이번 주 릴리즈", "changelog"

## Instructions

### 실행 순서

1. **기간 확인**
   - 사용자가 지정한 기간 사용
   - 미지정 시 최근 1주일 (`-P7D`)

2. **Linear 팀 확인**
   - `list_teams`로 얼추마당 팀 조회

3. **Linear 이슈 수집**
   - 해당 기간 내 Done 상태로 변경된 이슈 조회
   - 라벨별 분류: Feature, Improvement, Bug

4. **릴리즈 노트 생성**
   ```markdown
   ---
   title: "릴리즈 노트 {date_range}"
   category: product
   created: {today}
   updated: {today}
   author: "Claude"
   status: draft
   ---

   # 릴리즈 노트 ({date_range})

   ## 새로운 기능
   - {Feature 라벨 이슈들}

   ## 개선 사항
   - {Improvement 라벨 이슈들}

   ## 버그 수정
   - {Bug 라벨 이슈들}

   ## 상세 변경 사항
   | 이슈 | 프로젝트 | 설명 |
   |---|---|---|
   | ... | ... | ... |
   ```

5. **저장 및 보고**
   - `docs/product/release-notes/` 에 저장
   - 변경 요약 제공
