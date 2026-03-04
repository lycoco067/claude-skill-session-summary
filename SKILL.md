---
name: sum
description: 현재 대화 세션의 주요 결정사항과 확정된 기능을 요약하여 마크다운 파일로 저장합니다. "/sum" 또는 "회의 요약해줘" 요청 시 사용합니다.
allowed-tools: Read, Write, Bash, Glob
---

# Session Summary Generator

현재 대화 세션에서 논의된 내용을 분석하여 구조화된 회의록을 생성합니다.

## Trigger Keywords
- `/sum` - 새 회의록 생성
- `/sum [파일명]` - 기존 파일에 내용 추가 (예: `/sum 260202_meeting`)
- `/summary`
- `회의 요약`
- `세션 요약`
- `결정사항 정리`

## Execution Steps

### 0. 기존 파일 확인 (인자가 있는 경우)
사용자가 파일명을 명시한 경우 (예: `/sum 260202_meeting`):

1. **기존 파일 검색**:
   ```bash
   # claudedocs/meetings 폴더에서 해당 파일 찾기
   find claudedocs/meetings -name "*260202_meeting*" -type f
   ```

2. **파일이 존재하면**:
   - 기존 파일 내용을 Read로 읽기
   - 현재 세션에서 **새로 추가된 내용만** 분석
   - 기존 내용과 중복되지 않는 항목만 추출
   - 기존 파일에 **append** 방식으로 추가

3. **Append 템플릿**:
   ```markdown

   ---

   ## Session Update - YYYY.MM.DD HH:MM

   ### 추가된 기능 (Added Features)
   - [ ] 새로 확정된 기능

   ### 추가 결정사항 (Additional Decisions)
   - **결정 제목**: 내용

   ### 보완 사항 (Updates)
   - 기존 항목에 대한 업데이트 내용

   *Appended at: YYYY-MM-DD HH:MM*
   ```

4. **파일이 없으면**: 새 파일 생성 프로세스로 진행

### 1. 저장 경로 자동 설정
**경로 질문 없이 자동으로 `claudedocs/meetings/` 폴더에 저장합니다.**

### 2. 저장 폴더 생성/확인
폴더가 없으면 자동 생성:
```bash
mkdir -p claudedocs/meetings
```

### 2. 파일명 생성
- 형식: `YYMMDD_meeting.md`
- 예시: `260202_meeting.md`
- 오늘 날짜 기준으로 자동 생성

### 3. 대화 세션 분석
현재 세션의 대화 내용을 분석하여 다음 항목 추출:

#### 확정된 기능 (Confirmed Features)
- 구현하기로 결정된 기능들
- 사용자가 승인한 구현 방향
- 완료된 구현 사항

#### 주요 결정사항 (Key Decisions)
- 기술적 선택 (라이브러리, 아키텍처 등)
- 디자인 결정
- 우선순위 결정
- 스코프 조정

#### 논의 요약 (Discussion Summary)
- 검토된 옵션들
- 고려사항
- 향후 계획

### 4. 마크다운 파일 생성
다음 템플릿으로 저장:

```markdown
# Session Summary - YYYY.MM.DD

## Confirmed Features
- [ ] Feature 1: 설명
- [ ] Feature 2: 설명

## Key Decisions
1. **결정 제목**: 결정 내용 및 근거
2. **결정 제목**: 결정 내용 및 근거

## Discussion Summary
### 논의 주제 1
- 핵심 내용

### 논의 주제 2
- 핵심 내용

## Next Steps
- [ ] 다음 작업 1
- [ ] 다음 작업 2

---
*Generated at: YYYY-MM-DD HH:MM*
```

## Output Format

파일 저장 후 다음 정보 출력:
```
Session Summary saved to: claudedocs/meetings/YYMMDD_meeting.md

=== Summary Preview ===
[파일 내용 미리보기]
```

## Notes
- 한국어와 영어 혼용 가능
- 기술적 세부사항보다 결정사항에 집중
- 체크박스는 후속 작업 추적용
- 동일 날짜에 여러 세션인 경우: `YYMMDD_meeting_2.md` 형식 사용
