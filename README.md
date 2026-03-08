# obsidian-skills

Obsidian CLI integration skills for Claude Code.
Obsidian MCP를 대체하여 CLI 기반으로 Obsidian vault를 제어합니다.

## 요구사항

- Obsidian 1.12.4 이상
- Settings → General → "Command line interface" 활성화
- Obsidian 앱이 실행 중이어야 함

## 설치

```bash
# Claude Code 플러그인 폴더에 심링크 생성
ln -s /Users/worker01/Projects/tools/obidian-skills ~/.claude/plugins/obsidian-skills
```

그 후 `~/.claude/settings.json`에 추가:
```json
{
  "enabledPlugins": {
    "obsidian-skills": true
  }
}
```

## 포함된 Skills

| Skill | 설명 |
|-------|------|
| `/obsidian` | CLI 개요 및 전체 skill 안내 |
| `/obsidian-notes` | 노트 CRUD, 속성, 태그, 링크 관리 |
| `/obsidian-search` | 전체 텍스트 검색 및 쿼리 |
| `/obsidian-daily` | 일일 노트 열기·읽기·내용 추가 |
| `/obsidian-tasks` | 태스크 조회·필터·상태 변경 |
| `/obsidian-vault` | 플러그인·테마·동기화·발행·워크스페이스 |

## 명령어

| 명령어 | 설명 |
|--------|------|
| `/obsidian-help` | 전체 명령어 목록 표시 |

## 사용 예시

```bash
# 자동 트리거: "오늘 일일 노트에 회의 내용 추가해줘"
# → obsidian-daily skill 자동 로드

# 직접 호출
/obsidian-notes
/obsidian-search
/obsidian-tasks
```

## 관련

- [Obsidian CLI 공식 문서](https://help.obsidian.md/cli)
- [Obsidian URI 스킴](https://help.obsidian.md/Extending+Obsidian/Obsidian+URI)
