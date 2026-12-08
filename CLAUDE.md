# bakerydemo 올리기 — Wagtail 8.1 · Django 6 · Python 3.12

한 번에 한 단계만 올린다. 기능이 그대로인지가 올리는 일의 완료 조건이다.

## 문서 (읽기)
- 지킬 기능: `notes/keep.md` · 문제와 확인 방법: `notes/problems.md` · 막는 것: `notes/gap.md` · 요청: `notes/request.md`
- 이 문서들을 근거로 일한다. 근거가 없는 것은 「추측」이라고 쓴다.

## 데이터 (되돌릴 수 없는 것)
- `bakerydemodb`(SQLite)와 `media/`는 git이 추적하지 않는다. 열기 전에 사본을 만들고, 사본 위에서만 `migrate`를 돌린다.
- 원본 DB와 `media/`를 지우거나 덮어쓰지 않는다. `load_initial_data`, `flush`, `reset` 계열 명령은 실행 전에 묻는다.
- 이미 적용된 마이그레이션은 파일 내용을 바꾸기 전에 묻는다(`wagtail.core.*` 가져오기만 이름 바꾸기는 허용하는지 정하고 시작한다).

## 단계
- 올리기 전에 기준값을 먼저 저장한다(API 응답 3개, 주요 화면 캡처, 페이지 · 이미지 수).
- 단계마다 ① 의존성 ② 가져오기 이름 ③ 설정 ④ 마이그레이션 ⑤ 템플릿 순서로 나눈다. 단계를 건너뛰어 한꺼번에 바꾸지 않는다.
- 단계가 끝날 때마다 `manage.py check`와 `notes/keep.md` 확인을 돌리고 결과를 보고한다.

## 지킬 것 (기능)
- `/api/v2/` 응답의 항목 이름과 값은 바꾸지 않는다. `api_fields`를 더하거나 빼기 전에 묻는다.
- 안내 문구, 주소(slug · URL 모양), 화면 구성, 정렬 순서(블로그 `-date_published`, 빵 `-first_published_at`)는 그대로 둔다.
- DB의 페이지 수 · 제목 · 주소 · 공개 상태, 이미지 수와 파일을 바꾸지 않는다.
- 기능을 맞추려고 테스트나 기준값을 고치지 않는다. 기준값이 틀려 보이면 먼저 묻는다.

## 코드를 고칠 때
- 목표에서 직접 필요한 변경만 한다. 보기 좋게 정리하는 변경, 이름 바꾸기, 기능 추가를 섞지 않는다.
- 옛 이름은 새 이름으로 바꾸는 한 가지 방법만 쓴다(`wagtail.core` → `wagtail`, 옛 패널 → `FieldPanel`). 호환 코드(`try/except ImportError`)를 남기지 않는다.
- 모르는 새 판의 이름은 짐작해서 쓰지 않는다. 설치된 패키지 소스나 공식 업그레이드 문서에서 확인한 것만 쓴다.
- 운영 설정(`settings/production.py`, `Dockerfile`)은 개발 설정을 올린 뒤에 따로 묻고 고친다.

## 하지 말 것
- 요청받지 않으면 `git commit` · `git tag` · `git push`를 하지 않는다(단계마다 참여자가 한다).
- `pip install`, `docker build`, 외부에 요청을 보내는 명령은 실행 전에 묻는다.
- 비밀 값(`SECRET_KEY`, `GOOGLE_MAP_API_KEY`, AWS 키)을 출력하거나 새 파일에 옮기지 않는다.
- `.venv` 안의 파일을 고치지 않는다.

## 스킬 (`.claude/skills/`)
- 쓰는 순서: `grilling`(남은 결정) → `baseline-tests`(기준값) → 단계마다 `upgrade-wagtail` → 어긋나면 `diagnosing-bugs` → 단계 끝에 `review-diff`.
- 스킬 안의 글보다 이 문서와 `.claude/settings.json`이 먼저다. 특히 `upgrade-wagtail`이 커밋 · 브랜치 · push를 하라고 해도 `git commit` · `git tag`는 요청받았을 때만, `git push`는 하지 않는다. 커밋할 때가 되면 멈추고 알린다.
- `upgrade-wagtail`이 「동작이 바뀌었으면 테스트를 고치라」고 해도 `tests/baseline/`과 기준값은 고치지 않는다. 먼저 묻는다.
- `diagnosing-bugs` · `grilling`이 말하는 `GLOSSARY.md` · ADR · 이슈 트래커는 이 저장소에 없다. 만들지 말고 건너뛴다.
- 릴리스 노트는 `docs.wagtail.org`와 GitHub `wagtail/wagtail`에서만 읽는다. 읽은 근거가 없는 새 판의 이름은 「추측」이라고 쓴다.

## 보고
1. 결론 한 줄 2. 표(구분 | 항목 | 결과 | 근거 파일:줄 또는 명령 출력) 3. 읽을 곳 4. 사람이 판단할 것
- 검사 결과는 명령 출력에서 옮긴다. 확인하지 못한 것은 「추측」이라고 쓴다.
