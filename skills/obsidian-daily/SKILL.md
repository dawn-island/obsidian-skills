---
name: obsidian-daily
description: |
  Obsidian daily notes management via CLI - open, read, append, prepend daily notes.
  Use when user wants to work with today's daily note, add journal entries,
  log tasks or events to daily notes, or navigate between daily notes.
  Triggers: daily note, today's note, journal, obsidian daily, daily log,
  일일 노트, 오늘 노트, 데일리 노트, 일기, 오늘 기록
user-invocable: true
allowed-tools:
  - Bash
---

# Obsidian 일일 노트 관리

> Daily Notes 플러그인이 활성화되어 있어야 합니다.

## 기본 명령어

```bash
# 오늘의 일일 노트 열기
obsidian daily

# 특정 pane에서 열기
obsidian daily paneType=tab       # 새 탭
obsidian daily paneType=split     # 분할
obsidian daily paneType=window    # 새 창

# 일일 노트 경로 확인
obsidian daily:path

# 일일 노트 내용 읽기
obsidian daily:read

# 클립보드에 복사
obsidian daily:read --copy
```

## 내용 추가

```bash
# 일일 노트 끝에 추가
obsidian daily:append content="새 내용"

# 태스크 추가
obsidian daily:append content="- [ ] 할 일 항목"

# 메모 추가
obsidian daily:append content="\n## 메모\n\n새 메모 내용"

# 일일 노트 시작에 추가
obsidian daily:prepend content="## 오늘의 목표\n\n"
```

---

## 실전 워크플로우

### 아침 루틴 자동화

```bash
# 일일 노트 열고 목표 추가
obsidian daily:prepend content="## $(date '+%Y-%m-%d') 목표\n\n- [ ] \n- [ ] \n\n"
obsidian daily
```

### 빠른 메모 추가

```bash
# 시간과 함께 메모 기록
obsidian daily:append content="\n**$(date '+%H:%M')**: 빠른 메모 내용"
```

### 태스크 추가 스크립트

```bash
# 여러 태스크 한 번에 추가
obsidian daily:append content="\n## 추가 태스크\n- [ ] 이메일 확인\n- [ ] 코드 리뷰\n- [ ] 문서 업데이트"
```

### 일일 노트 내용 확인

```bash
# 오늘 일일 노트 읽기 후 검색
obsidian daily:read
obsidian tasks daily todo   # 오늘 미완료 태스크 확인
```

---

## 팁

- `obsidian daily:path`로 파일 경로를 확인하고 `obsidian append path=<경로>`로 직접 편집 가능
- `obsidian tasks daily`로 일일 노트의 태스크만 별도 확인 가능
- cron/launchd와 함께 사용해 자동 로깅 구현 가능
