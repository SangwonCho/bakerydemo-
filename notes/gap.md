# bakerydemo 올리기 — 막는 것과 깨질 수 있는 기능 (gap)

목표: Wagtail 8.1 · Django 6 · Python 3.12. 아직 아무것도 고치지 않았다.
근거는 코드 · 설정 · 의존성 목록 · Dockerfile을 읽은 것이다. 앱을 실행해서 확인한 값이 아니다.
"Wagtail 8.1에서 무엇이 빠졌는지"는 릴리스 노트로 확인하지 못했다. Wagtail 3~6에서 옛 이름을 없애 간 흐름과 Django 5~6의 제거 항목을 기억에서 가져왔고, 그런 항목은 「추측」으로 표시했다. 올리기 전에 8.1의 업그레이드 문서와 대조해야 한다.
저장소에는 자동 테스트가 하나도 없다.

## 1. 올리기를 막는 것 (그대로는 시작도 안 됨)

| # | 막는 것 | 근거(파일:줄) | 왜 막나 |
|---|---|---|---|
| B1 | 의존성 고정이 옛 판이다 | `requirements/base.txt:1-5` (Django 4.0, Wagtail 2.16, wagtailfontawesome 1.1, debug-toolbar 3.x), `production.txt:2-14` | 목표 판과 맞지 않아 먼저 다 바꿔야 한다 |
| B2 | `wagtail.core` 가져오기 | `base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9,11`, `search/views.py:5`, `navigation_tags.py:3`, `load_initial_data.py:8`, `urls.py:9` | 추측: `wagtail.core`는 Wagtail 3에서 `wagtail`로 바뀌었고 5에서 없어졌다. 서버가 안 뜬다 |
| B3 | 앱 등록 이름 `wagtail.core` | `settings/base.py:60` | 같은 이유로 `wagtail`로 바꿔야 한다 |
| B4 | 옛 패널 클래스 | `StreamFieldPanel`: `base/models.py:129,265,320,357` 등, `ImageChooserPanel`: 모델 파일 곳곳, `SnippetChooserPanel`: `blog/models.py:38`, `wagtail.admin.edit_handlers`: `base/models.py:8`, `blog/models.py:13`, `breads/models.py:7`, `locations/models.py:10` | 추측: 이 이름들은 `FieldPanel`과 `wagtail.admin.panels`로 합쳐지고 옛 이름은 5에서 제거됐다 |
| B5 | 마이그레이션 파일이 `wagtail.core.*`를 직접 가져온다 | `base/migrations/0001_initial.py:8-9` (`wagtail.core.blocks`, `wagtail.core.fields`)와 같은 꼴의 다른 앱 마이그레이션 | `wagtail.core`가 사라지면 `migrate`가 가져오기 단계에서 실패한다. 이미 적용된 마이그레이션 파일을 고쳐야 하는데 DB 기록과 어긋나지 않게 해야 한다 |
| B6 | `STATICFILES_STORAGE` 설정 | `settings/production.py:92` | 추측: Django 5.1에서 제거돼 `STORAGES`로 바꿔야 한다. 운영 설정만 해당한다 |
| B7 | `wagtail.contrib.modeladmin` | `settings/base.py:57`, `base/wagtail_hooks.py:1,71-72` | 추측: 별도 패키지로 분리됐고 이후 판에서 빠졌다. 관리자 메뉴의 「Bread Categories」「People」「Footer」가 사라진다 |
| B8 | 예전 Python 기준 환경 | `Dockerfile:1,33` (python:3.9), `runtime.txt` (3.10.2), `readme.md:120` (3.6~3.9) | 3.12로 올려도 이미지에 들어가는 `libpcre3`, `mime-support` 같은 apt 패키지가 새 Debian에 없을 수 있다(추측) |
| B9 | 오래된 운영 의존성 | `boto3==1.9.189`, `botocore<1.13`, `google-cloud-storage==1.20.0`, `django-storages<1.9`, `dj-database-url==0.4.1`, `whitenoise<5.1` (`production.txt:4-12`) | 추측: Python 3.12와 Django 6에서 설치나 가져오기가 실패할 수 있다 |
| B10 | Elasticsearch 5 검색 백엔드 | `settings/production.py:54` (`elasticsearch5`), `production.txt:2` | 추측: 새 Wagtail에는 이 백엔드가 없다. 환경 변수로 Elasticsearch를 켜는 운영 설정에서만 문제가 된다 |

## 2. 올리면 깨질 수 있는 기능

| 기능 | 깨질 수 있는 곳(파일:줄) | 어떻게 깨지나 | 확실도 |
|---|---|---|---|
| 본문(글·빵·매장·홈·문의) | `StreamField(...)`: `base/models.py:124,174,306,350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142` | 본문 저장 방식이 텍스트에서 JSON으로 바뀌는 단계(`use_json_field`)를 거쳐야 한다. 데이터 변환을 건너뛰면 본문이 비어 보이거나 오류가 난다 | 추측 |
| 데이터(페이지·이미지) | 위와 같음, `bakerydemodb`(SQLite 파일), `media/` | 마이그레이션이 본문 열을 바꾼다. 올리기 전 DB 사본 없이 실행하면 되돌릴 수 없다 | 추측 |
| 메뉴 활성 표시 | `templates/includes/header.html:27`, `base.html:12` (`calling_page=self`), `navigation_tags.py:55-63` | 템플릿 변수 `self`가 없어지면 `calling_page`가 비어서 위 메뉴의 `active` 표시가 조용히 사라진다. 오류는 안 난다 | 추측 |
| 빵 부스러기(breadcrumbs) | `navigation_tags.py:81-87` (`context.get('self')`) | `self`가 `None`이면 부스러기가 아무 것도 안 나온다. 같은 이유로 조용히 사라진다 | 추측 |
| 화면 표 나머지 `self` | `base.html:7` (본문 클래스), `gallery_page.html:5` (`self.image`) | `self`가 없어지면 본문 클래스 이름이 비고, 갤러리 대표 이미지가 안 나온다. 블록 템플릿의 `self`(`blockquote.html`, `heading_block.html`, `embed_block.html`)는 블록의 값이라 다른 경우다 | 추측 |
| 블로그 태그 | `blog/models.py:54-60,77-88` (`ClusterTaggableManager`, `ParentalKey`) | `django-modelcluster`와 `django-taggit`도 같이 올라간다. 태그 이어 붙이기와 `tag.url`을 만드는 코드(`get_tags`)가 같은 결과인지 확인이 필요하다 | 추측 |
| 블로그 목록 순서 | `blog/models.py:BlogIndexPage.get_context` (`-date_published`) | 코드는 그대로 두면 순서가 같다. 같은 발행일 글끼리의 순서는 DB 기본 순서에 달려 있어 바뀔 수 있다 | 추측 |
| 매장 영업 상태 | `locations/models.py:185-197` (`datetime.now()`, `strftime('%a')`) | 올리는 것과는 상관없는 코드지만, `settings/base.py:148`의 `TIME_ZONE='UTC'`가 바뀌거나 서버 환경이 바뀌면 같은 시각에 다른 문구가 나온다. 요일 이름은 서버 언어 설정에 따라 달라질 수 있다 | 코드로 확인 |
| 검색 | `search/views.py:23-35` (`.search()`, `Query.get`, `add_hit`), `settings/base.py:181` (`wagtail.search.backends.database`) | 데이터베이스 검색 방식이 새 판에서 바뀔 수 있어 같은 단어의 결과 순서나 개수가 달라질 수 있다. 결과 종류를 글·빵·매장으로 제한한 코드는 그대로다 | 추측 |
| 문의 | `base/models.py:330-367` (`AbstractEmailForm`, `FormField`), `form_page_landing.html` | 양식 기능의 모델과 마이그레이션이 올라가면서 제출 저장·감사 화면이 같은지 확인이 필요하다. 메일은 `settings/dev.py:5`, `production.py:31`에서 콘솔 출력이라 실제 발송은 확인 대상이 아니다 | 추측 |
| 외부 연동 API | `bakerydemo/api.py:1-17`, `urls.py:19` | `api_fields`를 지정한 모델이 없어서 응답 항목이 Wagtail 기본값에 그대로 달려 있다. 기본 항목이나 `meta` 구조가 판 사이에 바뀌면 외부 연동이 깨진다. 제일 조심할 곳이다 | 추측 |
| 관리자 메뉴 아이콘 | `base/wagtail_hooks.py` (`menu_icon='fa-suitcase'`, `'fa-users'`), `settings/base.py:65`, `head.html:30-31` | 새 관리자 화면은 SVG 아이콘을 쓰고, `wagtailfontawesome` 옛 판은 이 방식과 안 맞는다. 메뉴 아이콘이 안 보일 수 있다 (사용자 화면이 아니라 관리자 화면) | 추측 |
| 설정의 제거된 항목 | `settings/base.py:152` (`USE_L10N`) | 추측: Django 5.0에서 제거돼 효과가 없다. 오류는 안 나지만 정리 대상이다 | 추측 |
| 개발용 도구 | `urls.py:5,25` (`debug_toolbar`를 무조건 가져오고 `__debug__/`를 항상 등록), `settings/base.py:66,78` | 새 Django 6에 맞는 판으로 올려야 한다. 도구가 없는 환경(운영)에서는 가져오기부터 실패한다 | 코드로 확인 |
| 위 메뉴 · ☰ 단추 | `base.html:42-43` (`jquery-1.12.4`, `bootstrap.min.js`는 앱에 들어 있는 정적 파일) | 이 파일들은 앱 안에 있어 올려도 그대로다. 위험이 낮다 | 코드로 확인 |

## 3. 정리해서 볼 점
- 막는 것은 B2~B5가 핵심이다. `wagtail.core`와 옛 패널 이름은 한 번에 바꾸면 되지만, 이미 적용된 마이그레이션(B5)과 본문 저장 방식 변환은 데이터와 얽혀 있어서 순서를 정해야 한다.
- 한 번에 8.1까지 가는 것보다 중간 판을 거치는 것이 안전하다(추측). 단계마다 같은 체크리스트로 확인하는 방법이다.
- 가장 조용히 깨질 곳은 `self` 변수에 기대는 메뉴 활성 표시와 빵 부스러기, 그리고 외부 API 기본 항목이다. 오류가 안 나서 테스트 없이는 놓친다.
- 이 저장소에는 자동 테스트가 없다. 올리기 전에 `notes/keep.md`의 기능을 확인하는 테스트(특히 `/api/v2/pages/` 응답 저장본 비교)를 먼저 만들어야 한다.

## 사람이 판단할 것
- 목표를 한 번에 8.1로 갈지, 중간 판을 거칠지 정한다.
- 운영 환경에서 Elasticsearch, S3, Redis를 실제로 쓰는지 알려 준다(B9, B10의 무게가 달라진다).
- 외부 시스템이 쓰는 API 쿼리와 항목을 알려 준다.
