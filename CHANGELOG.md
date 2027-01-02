# Changelog

`codex` 브랜치(`~/.codex/` 설정)의 변경 이력이다. 형식은 [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)을 따른다. 버전 번호는 [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)을 따른다.

## 버전 규칙

| 올리는 자리 | 조건 | 예 |
|---|---|---|
| MAJOR | 기존 규칙을 지우거나 뜻을 반대로 바꾼다. 파일 구조를 바꾼다 | 규칙 삭제, 스킬 폴더 이름 변경 |
| MINOR | 규칙, 스킬, 설정 항목을 더한다 | 새 `skills/<name>/` 폴더 |
| PATCH | 규칙의 뜻을 바꾸지 않고 고친다 | 문구 수정, 오탈자, 설정값 조정 |

- 태그 이름은 `codex-v<MAJOR>.<MINOR>.<PATCH>`다. annotated 태그로 만든다.
- `claude-code` 브랜치는 `claude-code-v<MAJOR>.<MINOR>.<PATCH>` 태그로 버전을 따로 센다.
- 태그는 `.github/workflows/tag-release.yml` 워크플로가 만든다. `CHANGELOG.md`가 바뀐 푸시가 오면 워크플로가 맨 위 버전 제목을 읽는다. 같은 태그가 이미 있으면 워크플로는 태그를 만들지 않는다.

릴리스 절차:

1. `[Unreleased]`의 항목을 새 버전 제목 아래로 옮긴다.
2. 파일 끝의 비교 링크를 새 태그 이름으로 고친다.
3. 변경을 커밋한다.
4. 브랜치를 푸시한다.
5. GitHub Actions의 `Tag release` 실행 결과를 확인한다. 워크플로가 푸시한 커밋에 태그를 만든다.

## [Unreleased]

## [1.1.0] - 2027-01-02

`claude-code` 브랜치 1.1.0에 대응하는 버전이다.

### Added

- `config.toml`의 `model_context_window`: 컨텍스트 창 크기(토큰 수)다. 값은 `1000000`이다. `claude-code` 브랜치의 `autoCompactWindow` 값 `1000000`에 대응한다. 이 값이 모델의 최대 창 크기보다 크면 Codex는 최대 창 크기를 쓴다. Codex는 창 크기의 90%에서 자동 압축을 시작한다

## [1.0.0] - 2026-12-30

첫 버전이다. 이 시점에 브랜치가 담은 설정 전체를 적는다.

### Added

- 전역 지침 `AGENTS.md`: 언어, 응답 톤, Git 규칙, 에이전트 사용, 작업 원칙, 계획 수립, 다이어그램, 마크다운 작성, 문서 설명 방식, 코드 스타일, 보안
- 언어별 코드 스킬: `skills/cpp-cmake/`, `skills/python/`
- 문서 구조 스킬 `skills/docs-structure/`: research, spec, plan 골격과 `references/plan-template.md`
- 마크다운 스킬 `skills/markdown/`: 스냅샷 원칙, 굵게 표시와 한글 인접 문제, 숫자 범위 표기, Mermaid, 표 변환 기준
- 문서 설명 방식 스킬 `skills/writing-style/`: 쉬운 도입(ELI5)과 정확한 본문(ASD-STE100 기반)의 조합, 시각화 규칙, 문서 유형별 고정 뼈대, 상세도 세 단계
- 실행 설정 `config.toml`: 추론 강도, 승인 정책, 승인 검토기
- 명령 실행 승인 정책 `rules/default.rules`: `docker exec` 사전 허용
- 태그 생성 워크플로 `.github/workflows/tag-release.yml`: `CHANGELOG.md`가 바뀐 푸시에서 버전 태그를 만든다
- `CHANGELOG.md`와 버전 태그 `codex-v1.0.0`

[Unreleased]: https://github.com/tylee-yeonge/claude-setup/compare/codex-v1.1.0...codex
[1.1.0]: https://github.com/tylee-yeonge/claude-setup/compare/codex-v1.0.0...codex-v1.1.0
[1.0.0]: https://github.com/tylee-yeonge/claude-setup/releases/tag/codex-v1.0.0
