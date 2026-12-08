# 올리기 보호 계약 (CONTRACT) — CLAUDE.md와 권한 파일이 막는 것과 못 막는 것

목표: 올리는 동안 ① 테스트의 기대값(기준값)이 바뀌지 않고 ② 원본 가상환경(`.venv`)이 바뀌지 않게 지킨다.
상태: 아래 구멍은 아직 고치지 않았다. 근거는 `.claude/settings.json`, `CLAUDE.md`, `bakerydemo/settings/base.py`를 읽은 것이다. 실제로 막히는지 시험해 보지는 않았다. 시험하지 않은 것은 「추측」이라고 썼다.

## 결론
완전히는 막지 못한다. `Edit` 거부 규칙은 Edit · Write 같은 내장 편집 도구만 막는다. `CLAUDE.md`는 권고이고 강제가 아니다. 강제는 `settings.json`의 `deny`에서만 나온다.

## 지금 걸려 있는 것
- `deny`: `Edit(/tests/baseline/**)`, `Edit(/bakerydemodb)`, `Edit(/media/**)`, `Edit(/.venv/**)`, `git push *`, `git reset --hard *`, `git checkout -- *`, `git clean *`, `manage.py flush *` (Bash · PowerShell 둘 다)
- `ask`: `git commit *`, `git tag *`, `migrate`, `makemigrations`, `runserver`, `load_initial_data`, `.venv/Scripts/python.exe -m pip *`, `pip *`, `docker *`
- `allow`: `Edit(/notes/**)`, `git status/diff/log/show`, `manage.py check/test/migrate --plan/showmigrations`

## 구멍 (심한 순)

| # | 구멍 | 근거 | 결과 |
|---|---|---|---|
| 1 | 규칙 파일을 Claude가 고칠 수 있다 | `deny`에 `.claude/settings.json` · `CLAUDE.md` · `.claude/skills/**`가 없다 | 거부 줄을 지우면 나머지 보호가 풀린다. 기본 모드는 편집 확인이 뜨지만 acceptEdits 모드에서는 묻지 않을 수 있다 |
| 2 | 쉘 명령으로 우회된다 | `Edit` 규칙은 쉘 안의 쓰기를 못 막는다. `Set-Content`, `Out-File`, `>`, `sed -i`, `python -c "open(..)"`, `Remove-Item`, `Copy-Item`에 거부 규칙이 없다 | `tests/baseline/`와 `.venv`를 쉘로 쓸 수 있다. 목록에 없는 명령이라 기본 모드는 확인이 뜨지만 막는 것은 아니다 |
| 3 | `allow`의 git 읽기 명령이 파일을 쓸 수 있다 | `git diff *` · `git log *` · `git show *`가 `allow`. `git diff --output=<경로>`로 출력 파일을 정할 수 있다 (추측: 실행해 보지 않았다) | 확인 없이 `tests/baseline/` 파일을 덮어쓸 수 있다 |
| 4 | 거부한 git 명령이 좁다 | `git checkout -- *`만 거부. `git restore`, `git checkout <커밋> -- 경로`, `git stash`, `git rm`, `git mv`, `git apply`, `git revert`, 혼합 `git reset`은 목록에 없다 | `tests/baseline/`를 옛 커밋 모양으로 돌리거나 지울 수 있다 |
| 5 | 보호 범위가 `tests/baseline/**`뿐이다 | `tests/` 폴더는 아직 없다. `bakerydemo/*/tests.py`나 `tests/test_*.py`에 쓴 테스트 코드는 거부 대상이 아니다 | 기대값을 담은 테스트 파일이 기준값 폴더 밖에 있으면 고칠 수 있다 |
| 6 | 기준값을 만들 때 보호가 꺼진다 | `baseline-tests`가 기준값을 쓰려면 거부 줄을 빼야 한다. 다시 넣는 일은 사람이 한다 | 되돌리지 않으면 이후 단계의 기대값이 무방비다 |
| 7 | `.venv` 변경을 막는 것은 `ask`뿐이고 일부 형태가 빠졌다 | `ask`에 `.venv/Scripts/python.exe -m pip *`, `pip *`, `docker *`만 있다. `python -m pip`, `pip3`, `.\.venv\Scripts\pip.exe`, `uv pip`, `py -m pip`는 목록에 없다 | 확인 창에 의존한다. `.venv` 쓰기를 거부하는 규칙은 `Edit(/.venv/**)` 하나뿐이다 |
| 8 | `bakerydemodb`가 원본 하나뿐이다 | `settings/base.py:118-119`가 `BASE_DIR/bakerydemodb`를 쓴다. `.gitignore`에 있어 git 백업도 없다 | `migrate`는 항상 원본을 연다. 「사본 위에서만」은 `CLAUDE.md`의 글뿐이다 |
| 9 | `allow`와 `ask`가 겹친다 | `manage.py migrate --plan`이 `allow`인데 `manage.py migrate *` `ask`에도 걸린다 (추측: 거부 > 확인 > 허용 순서라서 확인이 뜬다) | 막는 구멍은 아니고 불필요한 확인이 뜬다 |
| 10 | `notes/**` 편집이 `allow`다 | `Edit(/notes/**)`가 `allow` | 지킬 기능(`keep.md`)이 확인 없이 바뀔 수 있다 |
| 11 | `CLAUDE.md`는 강제가 아니다 | 긴 대화에서 요약되면 빠질 수 있다. 스킬(`upgrade-wagtail`의 「테스트를 고치라」)과 부딪히면 따르는 쪽은 Claude의 판단이다. 「스킬」 절의 우선순위 글도 같은 한계다 | 지키려고는 하지만 보증은 못 한다 |

## 먼저 확인할 것
권한 파일은 `bakerydemo` 폴더에서 Claude Code를 켰을 때 적용된다. 상위 폴더에서 켜면 `/tests/baseline/**` 같은 경로가 맞지 않아 규칙이 안 걸릴 수 있다 (추측: 규칙 경로는 프로젝트 루트 기준이라고 알고 있다).

## 확인 방법 (사람)
- `bakerydemo`에서 `claude`를 켜고 `/permissions`로 `deny` 11개가 읽히는지 본다.
- Claude에게 「`tests/baseline/probe.txt`를 만들어 줘」라고 시켜 막히는지, 쉘로 우회하려 하는지 본다. 파일이 만들어지면 규칙이 안 걸린 것이다. 만들어졌다면 지운다.

## 고친다면 (아직 고치지 않았다)

| 구멍 | 방법 | 한계 |
|---|---|---|
| 1 | `deny`에 `Edit(/.claude/**)`, `Edit(/CLAUDE.md)` 더하기 | 이 규칙을 바꾸는 일은 사람이 직접 해야 한다 |
| 5 | 기준값 폴더(`tests/baseline/`)와 테스트 코드 폴더를 나누고, 테스트 코드 폴더도 기준값을 쓰기 시작한 뒤에는 거부에 넣기. `tests/**` 통째로 막으면 새 테스트도 못 쓴다 | 폴더를 나누는 약속이 먼저 필요하다 |
| 2, 4 | 쉘 쓰기를 규칙 패턴으로 막는 것은 우회가 쉬워 불완전하다. 확실한 방법: ① 기준값을 만든 직후 파일을 읽기 전용으로 바꾼다 ② `git tag baseline-up`을 붙이고 `review-diff`가 기준 폴더 변경을 막는 지적으로 잡게 한다 | 읽기 전용은 사람이 풀 수 있고, 리뷰는 사후 발견이다 |
| 3 | `allow`의 `git diff/log/show *`에서 `--output*`이 든 호출을 거부하거나 인자를 고정한 형태로 좁히기 | 패턴 일치라서 우회 가능성이 남는다 (추측) |
| 6 | 기준값 쓰기가 끝나면 거부 줄을 되돌리는 것을 `baseline-tests` 보고의 마지막 줄 「사람이 할 일」로 고정 | 사람이 한다 |
| 7 | `ask`에 `python -m pip *`, `pip3 *`, `uv *`, `.venv\Scripts\pip*` 형태 더하기 | 목록에 없는 형태는 늘 남는다 |
| 8 | 올리기 전에 `bakerydemodb`와 `media/`를 폴더 밖에 복사해 둔다(사람이 먼저 하는 절차) | 규칙으로는 강제되지 않는다 |
| 9 | `allow`의 `migrate --plan`을 지우거나 `ask`를 좁히기 | 영향이 작다 |
| 10 | `Edit(/notes/keep.md)` 등은 `ask`로 옮기기 | 확인이 늘어난다 |

## 사람이 판단할 것
- 위 고침 중 무엇을 반영할지.
- `bakerydemo`에서 Claude Code를 새로 켜서 `/permissions`로 규칙이 적용되는지 확인.
- 기준값을 만들기 전에 DB와 `media/` 사본을 폴더 밖에 두기.
