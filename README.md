# Claude Skills

Claude Code 공용 스킬/커맨드 모음. 프로젝트에 복사해서 바로 사용 가능.

## 사용법

### 방법 1: 프로젝트에 복사

```bash
# 원하는 스킬을 프로젝트의 .claude/commands/에 복사
cp commands/ship.md /your-project/.claude/commands/

# Claude Code에서 사용
/ship main
```

### 방법 2: 전체 스킬 한번에 복사

```bash
# 모든 커맨드를 프로젝트에 복사
cp -r commands/ /your-project/.claude/commands/
```

## 스킬 목록

| 스킬 | 설명 | 사용법 |
|------|------|--------|
| [ship](commands/ship.md) | PR → CI → 머지 → CD 배포 파이프라인 | `/ship main`, `/ship dev` |

## 커스텀 스킬 만들기

`.claude/commands/` 폴더에 `.md` 파일을 추가하면 `/파일명`으로 사용 가능.

- `$ARGUMENTS` — 사용자 입력 인자로 치환됨
- 마크다운 형식으로 작성
- Claude에게 지시하는 프롬프트 형태로 작성

## 프로젝트별 설정

`ship.md`의 `## 프로젝트 정보` 섹션을 본인 프로젝트에 맞게 수정:

```markdown
## 프로젝트 정보
- CI 워크플로: `ci`           # ← GitHub Actions 워크플로 이름
- CD 워크플로: `CD`           # ← CD 워크플로 이름
- 머지 전략: squash            # ← squash / merge / rebase
- CD 배포 대상: Vercel         # ← 배포 환경
- CD 소요시간: 보통 2-3분      # ← 예상 소요시간
```
