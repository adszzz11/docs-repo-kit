# weekly-report

주간 보고서를 Linear 데이터 기반으로 자동 생성한다.

## Trigger
다음 상황에서 이 스킬을 사용:
- "주간 보고", "weekly report", "주간 리포트"
- "이번 주 정리", "금주 현황"

## Instructions

### 실행 순서

1. **Linear 팀 확인**
   - `list_teams`로 얼추마당 팀 조회

2. **데이터 수집** (병렬 실행)
   - Linear 이슈: 최근 7일 업데이트 (`updatedAt: -P7D`)
   - Linear 프로젝트: 현재 상태
   - Linear 이니셔티브: 진행률

3. **분석**
   - 완료된 이슈 수 / 신규 이슈 수
   - 프로젝트별 진행률 변화
   - 블로커/리스크 식별

4. **보고서 생성**
   ```markdown
   ---
   title: "주간 보고 {week_range}"
   category: operations
   created: {today}
   updated: {today}
   author: "Claude"
   status: draft
   ---

   # 주간 보고 ({week_range})

   ## 핵심 요약
   - 완료: {N}건 | 신규: {N}건 | 진행중: {N}건

   ## 이니셔티브별 현황
   (Linear에서 조회된 이니셔티브 기반으로 동적 생성)

   ## 완료 항목
   - ...

   ## 진행중 항목
   - ...

   ## 블로커 / 리스크
   - ...

   ## 다음 주 계획
   - ...
   ```

5. **저장**
   - `docs/meeting-notes/{YYYY-MM-DD}-weekly-report.md` 에 저장
