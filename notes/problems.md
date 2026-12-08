# bakerydemo 올리기 — 풀어야 할 문제와 확인 방법 (problems)

목표: Wagtail 8.1 · Django 6 · Python 3.12. 아직 아무것도 고치지 않았다.
`notes/gap.md`에서 「올리기를 막는 줄」과, `notes/keep.md`의 기능을 깨뜨릴 수 있는 줄만 골랐다. 문제마다 근거와, 풀렸는지 직접 확인하는 방법을 붙였다.
근거는 코드 · 설정 · 의존성 목록 · Dockerfile을 읽은 것이다. 앱을 실행해서 확인한 값이 아니고, 확인 명령도 돌려 보지 않았다.
Wagtail 8.1 릴리스 노트는 확인하지 못했다. 「추측」이라고 쓴 곳은 올리기 전에 8.1 업그레이드 문서와 대조해야 한다.
명령은 `bakerydemo` 폴더에서 PowerShell로 실행하는 것을 기준으로 썼고, 가상환경 파이썬은 `.\.venv\Scripts\python.exe`다.

## 먼저: 올리기 전 기준값 저장
아래 확인은 「올리기 전」 값과 비교하는 것이 많다. 올리기 시작하기 전에 지금 상태에서 저장해 둔다.
- [ ] `/api/v2/pages/`, `/api/v2/images/`, `/api/v2/documents/`를 저장한다. 예: `Invoke-WebRequest http://127.0.0.1:8000/api/v2/pages/ -OutFile before-pages.json`
- [ ] 홈, 블로그 목록, 태그 화면, 빵 목록, 매장 상세, 검색 결과, 문의 화면을 브라우저에서 저장하거나 캡처한다.
- [ ] DB 파일(`bakerydemo`)과 `media/` 폴더를 통째로 복사해 둔다.
- [ ] 페이지 수와 이미지 수를 적어 둔다. 예: `.\.venv\Scripts\python.exe -c "import sqlite3;c=sqlite3.connect('bakerydemodb');print(c.execute('select count(*) from wagtailcore_page').fetchone(), c.execute('select count(*) from wagtailimages_image').fetchone())"` (DB 파일 이름이 `bakerydemodb`인지는 확인하지 못했다. `settings`의 `DATABASES`를 보고 맞춘다.)

## 1. 올리기를 막는 문제 (`gap.md` B1~B10)

| # | 문제 | 근거 | 풀렸는지 직접 확인하는 방법 |
|---|---|---|---|
| B1 | 의존성 고정이 옛 판 | `requirements/base.txt:1-5`, `production.txt:2-14` | `.\.venv\Scripts\python.exe -m pip install -r requirements\production.txt`가 오류 없이 끝나고, `.\.venv\Scripts\python.exe -m pip list`에서 Django 6.x, wagtail 8.1이 보인다 |
| B2 | `wagtail.core` 가져오기 | `base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9,11`, `search/views.py:5`, `navigation_tags.py:3`, `load_initial_data.py:8`, `urls.py:9` | `Select-String -Path bakerydemo -Pattern "wagtail\.core" -Recurse -Include *.py`의 결과가 비어 있고, `manage.py check`가 오류 없이 끝난다 |
| B3 | 앱 등록 이름 `wagtail.core` | `settings/base.py:60` | `Select-String bakerydemo\settings\base.py -Pattern "wagtail.core"`가 비어 있고 `manage.py check`가 통과한다 |
| B4 | 옛 패널 클래스 | `base/models.py:8,129,265,320,357` 등, `blog/models.py:13,38`, `breads/models.py:7`, `locations/models.py:10` | `Select-String -Path bakerydemo -Pattern "StreamFieldPanel\|ImageChooserPanel\|SnippetChooserPanel\|edit_handlers" -Recurse -Include *.py`가 비어 있고, 관리자(`/admin/`)에서 글 · 빵 · 매장 편집 화면이 열린다 |
| B5 | 마이그레이션이 `wagtail.core.*`를 가져온다 | `base/migrations/0001_initial.py:8-9`와 다른 앱의 같은 꼴 | `manage.py migrate --plan`이 가져오기 오류 없이 계획을 보여 주고, 복사해 둔 DB로 `manage.py migrate`가 끝난다. 끝난 뒤 페이지 수와 이미지 수가 위 기준값과 같다 |
| B6 | `STATICFILES_STORAGE` 설정 | `settings/production.py:92` | 운영 설정으로 `manage.py collectstatic --noinput`이 끝난다. `DJANGO_SETTINGS_MODULE=bakerydemo.settings.production`을 붙여 실행하고, 환경 변수 요구는 `Dockerfile:60`을 본다 |
| B7 | `wagtail.contrib.modeladmin` | `settings/base.py:57`, `base/wagtail_hooks.py:1,71-72` | `/admin/` 왼쪽 메뉴에 「Bread Categories」「People」「Footer」가 보이고 항목마다 목록이 열린다 |
| B8 | 예전 Python 기준 환경 | `Dockerfile:1,33`, `runtime.txt`, `readme.md:120` | `.\.venv\Scripts\python.exe --version`이 3.12.x이고, `docker build .`가 끝난다. 이미지에 쓰는 apt 패키지 오류가 없는지는 빌드 출력에서 본다 |
| B9 | 오래된 운영 의존성 | `production.txt:4-12` (`boto3`, `botocore`, `google-cloud-storage`, `django-storages`, `dj-database-url`, `whitenoise`) | B1의 `pip install`이 끝난 뒤 `.\.venv\Scripts\python.exe -c "import boto3, storages, whitenoise, dj_database_url"`가 오류 없이 끝난다. 운영에서 쓰지 않는 것은 목록에서 뺄지 정해야 한다 |
| B10 | Elasticsearch 5 백엔드 | `settings/production.py:54`, `production.txt:2` | 운영이 Elasticsearch를 쓰는 경우에만 해당한다. 그 환경에서 `ELASTICSEARCH_ENDPOINT`를 켜고 서버를 띄웠을 때 `manage.py check`가 통과하고 `/search/?q=bread`에 결과가 나온다. 쓰지 않는다면 이 줄은 해당 없음으로 닫는다 |

## 2. `keep.md`의 기능을 깨뜨릴 수 있는 문제 (`gap.md` 표 2에서 고름)

| 깨질 수 있는 기능 (`keep.md` 구역) | 문제 | 근거 | 풀렸는지 직접 확인하는 방법 |
|---|---|---|---|
| 본문 모양 (3 · 4 · 5 · 8 · 10) | 본문 저장 방식이 JSON으로 바뀌는 변환을 거치지 않으면 본문이 비거나 오류가 난다 (추측) | `StreamField(...)`: `base/models.py:124,174,306,350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142` | 복사해 둔 DB로 올린 뒤, 기준값으로 저장한 블로그 글 · 빵 · 매장 상세를 같은 주소로 열어 본문(문단 · 제목 · 이미지 · 인용 · 임베드)이 같은지 눈으로 견준다 |
| 데이터: 페이지와 이미지 (10) | 마이그레이션이 본문 열을 바꾼다 (추측) | 위와 같음, `bakerydemodb`, `media/` | 위 「기준값」의 페이지 수 · 이미지 수 명령을 올린 뒤 다시 돌려 숫자가 같은지 본다. `media/images/`의 아무 파일을 열어 본다 |
| 메뉴: 지금 구역 표시 (1) | `self` 변수가 없어지면 `active`가 조용히 사라진다 (추측) | `templates/includes/header.html:27`, `base.html:12`, `navigation_tags.py:55-63` | 블로그 목록 화면에서 위 메뉴의 「Blog」가 강조(active)로 보이는지 본다. 개발자 도구에서 해당 `<li>`에 `active` 클래스가 있는지도 본다 |
| 메뉴: 빵 부스러기 (1) | `self`가 `None`이면 빵 부스러기가 안 나온다 (추측) | `navigation_tags.py:81-87` | 블로그 글 상세나 빵 상세에서 화면 위에 홈 > … 경로가 보이는지 본다 |
| 갤러리 이미지 · 본문 클래스 (8) | `self`가 없으면 갤러리 대표 이미지와 본문 클래스가 비어 보인다 (추측) | `base.html:7`, `gallery_page.html:5` | 갤러리 페이지를 열어 위쪽 큰 이미지가 나오는지, 개발자 도구로 `<body class="template-…">`에 이름이 있는지 본다 |
| 블로그: 태그 (3) | `modelcluster` · `taggit` 판이 올라가며 태그 목록과 주소가 달라질 수 있다 (추측) | `blog/models.py:54-60,77-88` | 블로그 목록에서 태그를 눌러 주소가 `…/tags/<태그>/`이고 그 태그의 글만 남는지, 없는 태그 주소를 쳤을 때 안내와 함께 목록으로 돌아오는지 본다 |
| 블로그: 목록 순서 (3) | 같은 발행일 글의 순서가 DB 기본 순서에 달려 있다 (추측) | `blog/models.py`의 `get_context` (`-date_published`) | 블로그 목록의 글 제목 순서를 기준값 캡처와 위에서부터 견준다. 발행일이 같은 글이 있으면 그 글들의 순서를 따로 본다 |
| 매장: 영업 상태 문구 (5) | 시간대 · 서버 설정이 바뀌면 같은 시각에 다른 문구가 나온다 | `locations/models.py:185-197`, `settings/base.py:148` | 매장 상세에서 지금 시각과 영업시간 표를 견주어 「currently open」/「currently closed」가 맞는지 본다. `TIME_ZONE='UTC'`가 그대로인지도 본다 |
| 검색 (6) | 검색 방식이 바뀌면 결과 순서 · 개수가 달라질 수 있다 (추측) | `search/views.py:23-35`, `settings/base.py:181` | 기준값으로 저장한 검색어(예: bread)로 `/search/?q=…`를 열어 글 · 빵 · 매장만 나오는지, 개수와 순서가 같은지 견준다. 한 쪽 10개씩 나뉘는지도 본다 |
| 문의 (7) | 양식 모델과 제출 저장이 달라질 수 있다 (추측) | `base/models.py:330-367`, `form_page_landing.html` | 문의 화면에서 입력해 보내면 감사 화면과 `thank_you_text`가 나오는지, `/admin/`의 Forms에 제출이 쌓였는지 본다. 필수 칸을 비웠을 때 오류가 나는지도 본다 |
| 외부 연동 API (9) | 기본 응답 항목이 판 사이에 달라지면 연동이 깨진다. 가장 조심할 곳이다 (추측) | `bakerydemo/api.py:1-17`, `urls.py:19` | 올린 뒤 같은 세 주소를 다시 받아 `after-pages.json` 등으로 저장하고 기준값과 견준다: `fc before-pages.json after-pages.json`(Windows). `id`, `title`, `meta.type`, `meta.detail_url`, `meta.html_url`, `meta.slug`, `meta.first_published_at`와 `total_count`가 같아야 한다 |

## 골라내지 않은 줄
- `gap.md`의 「관리자 메뉴 아이콘」「`USE_L10N`」은 `keep.md`의 사용자 화면에 닿지 않아 뺐다.
- 「개발용 도구」(`urls.py:5,25`, `debug_toolbar`)는 `keep.md`의 기능이 아니라서 뺐다. 다만 새 Django에 맞는 판이 아니면 서버가 안 뜰 수 있으니 B1을 풀 때 같이 확인한다.
- 「위 메뉴 · ☰ 단추」는 `gap.md`가 위험이 낮다고 봤다. 그래도 `keep.md`의 기능이라, 좁은 화면(개발자 도구의 모바일 보기)에서 ☰를 눌러 메뉴가 열리는지는 마지막에 한 번 본다.

## 사람이 판단할 것
- 「기준값 저장」을 올리기 전에 해 둔다. 가장 중요하다.
- 목표를 한 번에 8.1로 갈지, 중간 판을 거칠지 정한다.
- 운영 환경에서 Elasticsearch, S3, Redis를 실제로 쓰는지 알려 준다(B9, B10의 무게가 달라진다).
