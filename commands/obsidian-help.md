---
name: obsidian-help
description: Show all available Obsidian CLI skills and commands
disable-model-invocation: true
user-invocable: true
---

# Obsidian Skills - 사용 가능한 명령어

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  obsidian-skills - Obsidian CLI Integration for Claude Code
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 Skills (자동 트리거 또는 직접 호출)

  /obsidian              Obsidian CLI 개요 및 빠른 참조
  /obsidian-notes        노트 생성·읽기·편집·삭제·속성·태그·링크
  /obsidian-search       전체 텍스트 검색, 컨텍스트 검색
  /obsidian-daily        일일 노트 열기·읽기·내용 추가
  /obsidian-tasks        태스크 조회·필터·완료 처리
  /obsidian-vault        플러그인·테마·동기화·발행·워크스페이스

📌 자주 쓰는 CLI 명령어

  obsidian open file="Note"          노트 열기
  obsidian create name="Note" open   노트 생성 후 열기
  obsidian read file="Note"          노트 내용 읽기
  obsidian append content="텍스트"   현재 노트에 추가
  obsidian search query="키워드"     전체 검색
  obsidian daily                     오늘 일일 노트 열기
  obsidian daily:append content=""   일일 노트에 추가
  obsidian tasks todo                미완료 태스크 목록
  obsidian task file="Note" line=5 toggle  태스크 토글

⚠️  필수 조건
  - Obsidian 1.12.4 이상
  - Settings → General → CLI 활성화
  - Obsidian 앱 실행 중

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

위 정보를 사용자에게 표시합니다.
