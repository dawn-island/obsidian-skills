---
name: obsidian-search
description: |
  Obsidian vault search via CLI - full-text search, context search, search UI.
  Use when user wants to search notes, find content in vault, filter by tags or properties,
  or locate files matching specific criteria.
  Triggers: search obsidian, find note, search vault, obsidian query, find in notes,
  옵시디언 검색, 노트 찾기, 볼트 검색, 내용 검색, 태그 검색
argument-hint: "[search query]"
user-invocable: true
allowed-tools:
  - Bash
---

# Obsidian 검색

## 기본 검색

```bash
# 기본 검색
obsidian search query="검색어"

# 특정 폴더 내 검색
obsidian search query="TODO" path="Projects"

# 결과 수 제한
obsidian search query="meeting" limit=20

# 대소문자 구분
obsidian search query="API" case

# JSON 출력
obsidian search query="TODO" format=json

# 클립보드에 복사
obsidian search query="TODO" --copy
```

## 컨텍스트 검색

검색어 주변 문맥을 포함해 반환합니다.

```bash
obsidian search:context query="project deadline"
obsidian search:context query="TODO" path="Work"
```

## 검색 UI 열기

```bash
# 검색 패널 열기
obsidian search:open

# 검색어로 검색 패널 열기
obsidian search:open query="TODO"
```

---

## Obsidian 검색 쿼리 문법

Obsidian은 강력한 검색 문법을 지원합니다.

### 기본 연산자

```
# 단어 포함
meeting notes

# 정확한 구문
"exact phrase"

# 파일명에서 검색
file:filename

# 경로에서 검색
path:Projects/

# 태그 검색
tag:#work
tag:#project/active

# 속성(frontmatter) 검색
[priority: high]
[status: done]
```

### 불리언 연산자

```
# AND (기본값 - 공백으로 구분)
meeting notes 2024

# OR
work OR personal

# NOT
meeting -cancelled

# 그룹핑
(work OR project) meeting
```

### 고급 검색

```
# 체크박스 상태
task-todo:      # 미완료 태스크
task-done:      # 완료된 태스크

# 섹션 내 검색
section:"## 안건" notes

# 블록 내 검색
block:"important"

# 줄 내 검색
line:TODO
```

---

## 실전 예제

```bash
# 미완료 태스크가 있는 노트 찾기
obsidian search query="task-todo:"

# 특정 태그 노트 검색
obsidian search query="tag:#work" limit=50

# 지난주 회의 노트 검색
obsidian search query="meeting 2024" path="Meetings"

# 컨텍스트와 함께 버그 관련 노트 검색
obsidian search:context query="bug fix" path="Dev"

# 결과를 JSON으로 저장
obsidian search query="TODO" format=json | python3 -m json.tool > todos.json
```
