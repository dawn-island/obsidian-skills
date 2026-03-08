---
name: obsidian-vault
description: |
  Obsidian vault administration via CLI - plugins, themes, snippets, sync, publish, workspaces.
  Use when user wants to manage vault plugins, change themes, check sync status,
  publish notes, manage workspaces, or control vault-level settings.
  Triggers: obsidian plugin, obsidian theme, obsidian sync, obsidian publish,
  obsidian workspace, vault settings, snippet, CSS snippet,
  옵시디언 플러그인, 옵시디언 테마, 옵시디언 동기화, 옵시디언 발행, 워크스페이스
argument-hint: "[plugin/theme name]"
user-invocable: true
allowed-tools:
  - Bash
---

# Obsidian Vault 관리

## 플러그인 관리

```bash
# 플러그인 목록
obsidian plugins
obsidian plugins filter=core          # 코어 플러그인만
obsidian plugins filter=community     # 커뮤니티 플러그인만
obsidian plugins versions             # 버전 포함

# 활성화된 플러그인만
obsidian plugins:enabled
obsidian plugins:enabled filter=community

# 특정 플러그인 정보
obsidian plugin id="dataview"

# 플러그인 활성화/비활성화
obsidian plugin:enable id="dataview"
obsidian plugin:disable id="dataview"

# 플러그인 설치 (활성화 포함)
obsidian plugin:install id="dataview" enable

# 플러그인 제거
obsidian plugin:uninstall id="dataview"

# 플러그인 새로고침 (개발자용)
obsidian plugin:reload id="my-plugin"
```

## 테마 관리

```bash
# 설치된 테마 목록
obsidian themes
obsidian themes versions

# 현재 테마 확인
obsidian theme

# 특정 테마 정보
obsidian theme name="Minimal"

# 테마 변경
obsidian theme:set name="Minimal"
obsidian theme:set name="Things"

# 테마 설치 (활성화 포함)
obsidian theme:install name="Minimal" enable

# 테마 제거
obsidian theme:uninstall name="Old Theme"
```

## CSS 스니펫

```bash
# 스니펫 목록 (전체 / 활성화만)
obsidian snippets
obsidian snippets:enabled

# 스니펫 활성화/비활성화
obsidian snippet:enable name="custom-style"
obsidian snippet:disable name="custom-style"
```

## 동기화 (Obsidian Sync)

> Obsidian Sync 구독이 필요합니다.

```bash
# 동기화 상태 및 사용량
obsidian sync:status

# 동기화 일시 중지/재개
obsidian sync off
obsidian sync on

# 버전 이력
obsidian sync:history
obsidian sync:history file="My Note"
obsidian sync:history total

# 특정 버전 읽기
obsidian sync:read file="My Note" version=3

# 특정 버전으로 복원
obsidian sync:restore file="My Note" version=2

# 삭제된 파일 목록
obsidian sync:deleted
obsidian sync:deleted total
```

## 발행 (Obsidian Publish)

> Obsidian Publish 구독이 필요합니다.

```bash
# 발행 사이트 정보
obsidian publish:site

# 발행된 파일 목록
obsidian publish:list
obsidian publish:list total

# 변경 상태 확인
obsidian publish:status
obsidian publish:status new        # 새 파일만
obsidian publish:status changed    # 변경된 파일만
obsidian publish:status deleted    # 삭제된 파일만

# 파일 발행
obsidian publish:add               # 현재 파일
obsidian publish:add changed       # 변경된 파일 전체

# 발행 취소
obsidian publish:remove

# 발행 사이트에서 파일 열기
obsidian publish:open
```

## 워크스페이스

```bash
# 현재 워크스페이스 트리 보기
obsidian workspace
obsidian workspace ids

# 저장된 워크스페이스 목록
obsidian workspaces
obsidian workspaces total

# 워크스페이스 저장
obsidian workspace:save name="코딩 레이아웃"

# 워크스페이스 로드
obsidian workspace:load name="코딩 레이아웃"

# 워크스페이스 삭제
obsidian workspace:delete name="Old Layout"

# 열린 탭 목록
obsidian tabs
obsidian tabs ids

# 최근 파일
obsidian recents
obsidian recents total
```

## 일반 명령어

```bash
# 앱 정보
obsidian version

# 앱 새로고침
obsidian reload

# 앱 재시작
obsidian restart

# 웹 뷰어 열기
obsidian web url="https://example.com"
obsidian web url="https://example.com" newtab
```

## 개발자 도구

```bash
# DevTools 토글
obsidian devtools

# 스크린샷 촬영
obsidian dev:screenshot
obsidian dev:screenshot path=screenshot.png

# 콘솔 메시지
obsidian dev:console
obsidian dev:console level=error
obsidian dev:console clear

# CSS 검사
obsidian dev:css selector=".workspace-leaf"
obsidian dev:css selector=".nav-file-title" prop=color

# DOM 조회
obsidian dev:dom selector=".markdown-preview-view"

# JavaScript 실행
obsidian eval code="app.vault.getFiles().length"
obsidian eval code="app.workspace.getActiveFile()?.path"

# 디버거 연결
obsidian dev:debug on

# 모바일 에뮬레이션
obsidian dev:mobile on
```

---

## 실전 예제

```bash
# 커뮤니티 플러그인 현황 파악
obsidian plugins:enabled filter=community

# Dataview 플러그인 설치 및 활성화
obsidian plugin:install id="dataview" enable

# 테마 변경
obsidian theme:set name="Minimal"

# 동기화 상태 확인 후 용량 파악
obsidian sync:status

# 발행 전 변경사항 확인 후 발행
obsidian publish:status changed
obsidian publish:add changed

# vault 파일 수 확인 (eval 활용)
obsidian eval code="app.vault.getFiles().length"
```
