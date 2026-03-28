현재 브랜치의 변경사항을 **$ARGUMENTS** 브랜치에 PR로 올리고, CI 통과 확인 후 머지하고, CD 배포까지 완료하는 전체 파이프라인을 실행해줘.

> **타겟 브랜치**: `$ARGUMENTS` (필수 — 미지정 시 사용자에게 물어볼 것)

## 사용법
```
/ship main      # main 브랜치로 ship
/ship dev       # dev 브랜치로 ship
```

## 절차

1. **인자 확인**: `$ARGUMENTS`가 비어있으면 사용자에게 타겟 브랜치를 물어본다.
2. **브랜치 준비**: 현재 변경사항이 커밋되지 않았으면 새 브랜치 생성 후 커밋. 이미 브랜치에 있으면 그대로 사용.
3. **PR 생성**: `gh pr create --base $ARGUMENTS` — 변경 내용을 분석해서 제목과 요약을 자동 작성.
4. **CI 대기**: `gh pr checks <PR번호> --watch`로 CI 통과 대기. 실패 시 로그 확인 후 수정.
5. **머지**: `gh pr merge <PR번호> --squash --delete-branch`
6. **CD 확인** (main인 경우만):
   - `gh run list --branch main --limit 1`로 CD 워크플로 찾고 `gh run watch <run-id>`로 완료 대기.
   - **dev 등 다른 브랜치**인 경우 CD 단계는 스킵하고 머지 완료로 종료.
7. **결과 보고**: 각 단계별 성공/실패 테이블로 보고.

## 브랜치별 동작 차이

| 타겟 브랜치 | PR | CI | 머지 | CD |
|------------|----|----|------|-----|
| `main`     | ✅ | ✅ | squash | ✅ 자동 배포 |
| `dev`      | ✅ | ✅ | squash | ⏭️ 스킵 |
| 기타        | ✅ | ✅ | squash | ⏭️ 스킵 |

## 프로젝트 정보 (← 프로젝트에 맞게 수정)
- CI 워크플로: `ci`
- CD 워크플로: `CD` (main push 시 자동 트리거)
- 머지 전략: squash
- CD 배포 대상: (배포 환경 기입)
- CD 소요시간: 보통 5-8분

## 주의사항
- CI 실패 시 머지하지 말 것
- CD 실패 시 `gh run view <run-id> --log-failed`로 원인 확인
- 커밋 메시지에 `Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>` 포함
