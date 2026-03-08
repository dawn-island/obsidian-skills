---
name: obsidian-tasks
description: |
  Obsidian task management via CLI - list, filter, toggle, complete tasks across vault.
  Use when user wants to see TODO items, complete tasks, filter tasks by status,
  or manage checkboxes in Obsidian notes.
  Triggers: obsidian tasks, todo list, task management, obsidian todo, complete task,
  toggle task, check task, task status, task filter,
  옵시디언 태스크, 할 일 목록, 태스크 관리, 할 일, 완료 처리, 체크박스
argument-hint: "[file or filter options]"
user-invocable: true
allowed-tools:
  - Bash
---

# Obsidian 태스크 관리

## 태스크 목록 조회

```bash
# 전체 vault 태스크 조회
obsidian tasks

# 특정 파일의 태스크
obsidian tasks file="My Note"

# 특정 폴더 내 태스크
obsidian tasks path="Projects"

# 일일 노트의 태스크
obsidian tasks daily

# 미완료 태스크만
obsidian tasks todo
obsidian tasks file="Project" todo

# 완료된 태스크만
obsidian tasks done

# 상세 정보 포함
obsidian tasks verbose

# 태스크 수만 확인
obsidian tasks total
obsidian tasks file="My Note" total

# 커스텀 상태로 필터링 (예: "/" = 진행중)
obsidian tasks status="/"
```

---

## 태스크 상태 변경

태스크를 변경하려면 `ref` (파일경로:줄번호) 형식을 사용합니다.

```bash
# 태스크 상태 토글 (완료 ↔ 미완료)
obsidian task ref="My Note:8" toggle

# 완료로 표시
obsidian task ref="My Note:8" done

# 미완료로 표시
obsidian task ref="My Note:8" todo

# 커스텀 상태로 변경
obsidian task ref="My Note:8" status="/"

# 일일 노트의 특정 줄 태스크 완료
obsidian task daily line=3 done

# 파일과 줄번호로 지정
obsidian task file="Project Note" line=12 toggle
```

---

## 실전 워크플로우

### 오늘 할 일 확인

```bash
# 전체 미완료 태스크
obsidian tasks todo

# 일일 노트의 미완료만
obsidian tasks daily todo
```

### 특정 프로젝트 태스크 추적

```bash
# Projects 폴더의 모든 태스크
obsidian tasks path="Projects" todo

# 수만 확인
obsidian tasks path="Projects" total
```

### 태스크 검색 후 완료 처리

```bash
# 1. 태스크 위치 확인
obsidian tasks file="Meeting Notes" verbose

# 2. 특정 태스크 완료 처리
obsidian task file="Meeting Notes" line=15 done
```

### 완료 태스크 통계

```bash
# 파일별 완료/전체 태스크 수
obsidian tasks file="Weekly Review" done
obsidian tasks file="Weekly Review" total
```

---

## 태스크 상태 유형

| 문자 | 의미 |
|------|------|
| ` ` (공백) | 미완료 (기본) |
| `x` | 완료 |
| `/` | 진행 중 |
| `-` | 취소됨 |
| 기타 | 커스텀 상태 |

> 커스텀 상태는 Tasks 플러그인 또는 관련 플러그인이 필요할 수 있습니다.
