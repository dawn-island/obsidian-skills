---
name: obsidian-notes
description: |
  Obsidian note management - create, read, edit, move, delete notes via CLI.
  Covers file CRUD, properties/frontmatter, tags, links, outlines, bookmarks, templates.
  Use when user wants to manage Obsidian notes, read note content, add text to notes,
  update note properties, or navigate note links.
  Triggers: create note, read note, edit note, append note, note properties, note tags,
  note template, obsidian file, move note, delete note, note outline, note links,
  노트 생성, 노트 읽기, 노트 편집, 노트 추가, 노트 속성, 노트 태그, 노트 링크
argument-hint: "[note name or path]"
user-invocable: true
allowed-tools:
  - Bash
---

# Obsidian 노트 관리

## 노트 조회

```bash
# 활성 파일 정보 / 특정 파일 정보
obsidian file
obsidian file file="Recipe"
obsidian file path="Cooking/Recipe.md"

# 파일 목록
obsidian files
obsidian files folder="Projects"
obsidian files ext=md

# 폴더 목록
obsidian folders
obsidian folders folder="Projects"

# 아웃라인
obsidian outline
obsidian outline file="My Note" format=tree   # tree | md | json
obsidian outline total

# 단어 수
obsidian wordcount
obsidian wordcount file="Essay" words
obsidian wordcount characters
```

## 노트 읽기

```bash
# 현재 활성 파일 읽기
obsidian read

# 특정 파일 읽기
obsidian read file="My Note"
obsidian read path="Projects/My Note.md"

# 읽고 클립보드에 복사
obsidian read file="My Note" --copy
```

## 노트 생성

```bash
# 기본 생성
obsidian create name="New Note"

# 내용 포함
obsidian create name="New Note" content="# 제목\n\n본문"

# 템플릿 사용
obsidian create name="New Note" template="Daily Template" open

# 클립보드 내용으로 생성
obsidian create name="New Note" clipboard open

# 기존 파일 덮어쓰기
obsidian create name="Existing Note" content="새 내용" overwrite

# 생성 후 열기
obsidian create name="Meeting Notes" content="## 회의 노트" open

# 새 탭/분할/창으로 열기
obsidian open file="My Note" paneType=tab      # tab | split | window
```

## 노트 편집

```bash
# 파일 끝에 내용 추가
obsidian append content="새 내용"
obsidian append content="- 새 항목" file="Todo List"
obsidian append content=" 계속 텍스트" inline   # 새 줄 없이

# 파일 시작에 내용 추가
obsidian prepend content="# 머리말\n\n"
obsidian prepend content="urgent: true\n" file="My Note"

# 이름 변경
obsidian rename name="New Name"
obsidian rename name="New Name" file="Old Name"

# 파일 이동
obsidian move to="Projects/Subproject"
obsidian move to="Archive/2024" file="Old Project"

# 파일 삭제 (기본: 휴지통)
obsidian delete
obsidian delete file="Draft"
obsidian delete file="Temp" permanent   # 영구 삭제
```

## 속성 (Frontmatter)

```bash
# 속성 목록
obsidian properties
obsidian properties file="My Note"
obsidian properties counts sort=count

# 속성 읽기
obsidian property:read name="status"

# 속성 설정
obsidian property:set name="status" value="completed"
obsidian property:set name="priority" value="high" type=text
obsidian property:set name="done" value=true type=checkbox
obsidian property:set name="created" value="2024-01-01" type=date
obsidian property:set name="tags" value="project,work" type=list
obsidian property:set name="rating" value=5 type=number

# 속성 삭제
obsidian property:remove name="draft"
```

## 태그

```bash
obsidian tags                    # 전체 태그 목록
obsidian tags counts             # 사용 횟수 포함
obsidian tags counts sort=count  # 횟수 기준 정렬
obsidian tag name="project" verbose
```

## 링크

```bash
obsidian backlinks               # 역링크
obsidian backlinks counts total
obsidian links                   # 나가는 링크
obsidian links file="My Note"
obsidian unresolved              # 미해결 링크
obsidian unresolved verbose counts
obsidian orphans                 # 들어오는 링크 없는 파일
obsidian deadends                # 나가는 링크 없는 파일
```

## 템플릿

```bash
obsidian templates               # 템플릿 목록
obsidian templates total
obsidian template:read name="Daily Note"
obsidian template:read name="Meeting" resolve
obsidian template:insert name="Meeting Template"
```

## 북마크

```bash
obsidian bookmarks               # 북마크 목록
obsidian bookmarks verbose format=json

# 북마크 추가
obsidian bookmark file="Important Note" title="중요 노트"
obsidian bookmark folder="Projects" title="프로젝트"
obsidian bookmark search="status:todo" title="할 일"
obsidian bookmark url="https://example.com" title="참고 링크"
```

## 최근 파일

```bash
obsidian recents
obsidian recents total
```

---

## 실전 예제

```bash
# 회의 노트 자동 생성
obsidian create \
  name="Meeting $(date +%Y-%m-%d)" \
  content="# 회의 노트\n\n## 안건\n\n## 결정사항\n\n## 액션 아이템" \
  open

# 오늘 할 일 추가
obsidian append content="\n- [ ] $(date +%H:%M) 새 태스크" file="Daily"

# 속성 업데이트
obsidian property:set name="reviewed" value=true type=checkbox file="Draft Post"
obsidian property:set name="status" value="published" file="Draft Post"
```
