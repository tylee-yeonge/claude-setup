# claude-setup

AI 코딩 에이전트의 전역 설정을 도구별 브랜치로 관리하는 저장소다. `main` 브랜치에는 이 안내 문서만 있고, 실제 설정 파일은 도구별 브랜치에 있다.

## 브랜치 구성

| 브랜치 | 대상 도구 | 작업 트리 위치 | 추적 파일 |
|---|---|---|---|
| `main` | 없음 | 없음 | `README.md` |
| `claude-code` | Claude Code | `~/.claude/` | `CLAUDE.md`, `settings.json`, `rules/*.md` |
| `codex` | Codex | `~/.codex/` | `AGENTS.md`, `config.toml`, `rules/default.rules`, `skills/` |

`claude-code`와 `codex` 브랜치는 각 도구의 설정 폴더를 그대로 작업 트리로 쓴다. 두 브랜치의 `.gitignore`는 모든 파일을 무시한 뒤 추적할 파일만 허용하므로, 인증 정보와 세션 기록 같은 도구 내부 파일은 커밋되지 않는다.

## 설정 항목 대응

| 역할 | `claude-code` | `codex` |
|---|---|---|
| 전역 지침 | `CLAUDE.md` | `AGENTS.md` |
| 공통 규칙 (코드 스타일, Git, 보안) | `rules/code-style.md`, `rules/git-workflow.md`, `rules/security.md` | `AGENTS.md`에 포함 |
| 언어별 코드 규칙 | `rules/cpp-cmake.md`, `rules/python.md` | `skills/cpp-cmake/`, `skills/python/` |
| 문서 작성 규칙 | `rules/markdown.md`, `rules/docs-structure.md`, `rules/plan-template.md` | `skills/markdown/`, `skills/docs-structure/` |
| 실행 설정 | `settings.json` | `config.toml` |
| 명령 허용 목록 | `settings.json`의 `permissions.allow` | `rules/default.rules` |

Codex의 `rules/`는 명령 실행 승인 정책(`.rules`) 폴더다. 지침 문서는 `AGENTS.md`와 `skills/`에 둔다.

## 적용 방법

설정 폴더에 저장소를 연결하고 해당 브랜치를 체크아웃한다. 브랜치가 추적하는 파일과 같은 이름의 파일이 이미 있으면 `git switch`가 덮어쓰기를 거부하므로, 기존 파일을 다른 곳으로 옮긴 뒤 다시 실행한다.

### Claude Code

```bash
mkdir -p ~/.claude && cd ~/.claude
git init
git remote add origin https://github.com/tylee-yeonge/claude-setup.git
git fetch origin claude-code
git switch claude-code
```

### Codex

```bash
mkdir -p ~/.codex && cd ~/.codex
git init
git remote add origin https://github.com/tylee-yeonge/claude-setup.git
git fetch origin codex
git switch codex
```

Codex CLI는 `~/.codex/skills/`의 스킬을 그대로 읽는다(codex-cli 0.179.0 기준). 스킬이 목록에 나타나지 않으면 사용자 스킬 위치인 `~/.agents/skills/`에 심볼릭 링크를 건다.

```bash
mkdir -p ~/.agents/skills
for d in ~/.codex/skills/*/; do ln -s "${d%/}" ~/.agents/skills/; done
```

`codex` 브랜치에 스킬을 추가할 때는 `.gitignore` 허용 목록에도 해당 스킬 폴더를 추가한다.

### 이미 저장소가 연결된 폴더

```bash
git fetch origin
git switch claude-code   # ~/.codex 에서는 codex
```
