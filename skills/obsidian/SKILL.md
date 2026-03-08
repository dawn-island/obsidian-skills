---
name: obsidian
description: |
  Obsidian CLI integration hub - control Obsidian from terminal.
  Use when user wants to interact with Obsidian vault, needs help with Obsidian commands,
  or asks about available Obsidian CLI features.
  Triggers: obsidian, obsidian help, obsidian commands, what can obsidian do,
  옵시디언, 옵시디언 도움말, 옵시디언 명령어, 볼트
user-invocable: true
allowed-tools:
  - Bash
---

# Obsidian CLI 통합 가이드

Obsidian CLI를 통해 터미널에서 Obsidian vault를 제어합니다.

## 필수 조건

- Obsidian 1.12.4 이상
- Settings → General → "Command line interface" 활성화
- Obsidian 앱이 **반드시 실행 중**이어야 함

## 사용 가능한 Skills

| Skill | 용도 | 주요 명령어 |
|-------|------|------------|
| `/obsidian-notes` | 노트 CRUD, 속성, 태그, 링크 | create, read, append, delete |
| `/obsidian-search` | 전체 텍스트 검색 | search, search:context |
| `/obsidian-daily` | 일일 노트 관리 | daily, daily:read, daily:append |
| `/obsidian-tasks` | 태스크 조회/완료 | tasks, task toggle |
| `/obsidian-vault` | 플러그인·테마·동기화·발행 | plugins, sync, publish |

## 빠른 시작 예제

```bash
# 노트 열기
obsidian open file="My Note"

# 노트 생성 후 열기
obsidian create name="회의 2024-01-15" content="# 회의 노트" open

# 검색
obsidian search query="TODO" limit=10

# 일일 노트에 항목 추가
obsidian daily:append content="- [ ] 할 일 항목"

# 태스크 목록
obsidian tasks todo
```

## Vault 선택 (다중 Vault)

```bash
# 특정 vault 지정
obsidian vault="My Vault" <command>
```

---

원하는 작업을 말씀해주시면 적합한 skill을 안내하거나 직접 CLI 명령어를 실행합니다.
