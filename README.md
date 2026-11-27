# TapasCrawler

### Reads Tapas episode comments - text, author, date and like count - from the JSON endpoint the site's own JavaScript calls.

Live-tested on **2026-11-27 (UTC)** from a Korean IP with plain `requests`, no login and no API key. The collected sample in `samples/tapas_sample.csv` holds **20 real rows** from that run.

The complete research record for **all 16 platforms** that were probed (including the ones that are blocked and why) is in [`docs/ALL_PLATFORMS_TESTED.md`](docs/ALL_PLATFORMS_TESTED.md).

### What it collects

Tapas hosts many Korean-origin webtoons republished for English readers (e.g. Revenge of the Baskerville Bloodhound), and its comment section is where those readers discuss them.

### How it gets the data

**JSON with an HTML fragment inside.** `data.html` holds the rendered comment list; `data.pagination.has_next` drives paging.

```
GET https://tapas.io/comment/<episode_id>?page=<n>&sort=NEWEST
    X-Requested-With: XMLHttpRequest
    Referer: https://tapas.io/episode/<episode_id>
```

* Each comment is `div.comment-row-wrap#comment-row-<id>`: `a.writer__name` (author), `p.writer__date` (`Nov 10, 2026`), `div.js-comment-body` (text), `a#comment-like-<id>[data-cnt]` (likes).
* **Decoy:** `GET /episode/<id>/comments?page=1` also answers 200 JSON, but its HTML is the empty section shell (`js-comment-disabled`, `data-cnt="0"`). The real list only comes from `/comment/<id>`.
* Series pages (`https://tapas.io/series/<id>/info`) list episodes as `/episode/<digits>`.

### Required Libraries

```
python -m pip install -r requirements.txt
```

`requests`, `beautifulsoup4`, `lxml` — nothing else. No browser, no account, no token.

### Usage

```
python TapasCrawler.py                                   # defaults, 20-ish rows
python TapasCrawler.py --limit 50 --out my_run.csv
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--series` | Revenge of the Baskerville Bloodhound | series URL (`/series/<id>/info`), repeatable |
| `--episodes` | `1` | episodes read per series |
| `--pages` | `1` | comment pages per episode |
| `--limit` | `25` | max rows |
| `--out` | `TapasCrawlerResults.csv` | output CSV path |
| `--days N` | off | only items from the last N days (`7` = last week, `30` = last month) |
| `--since YYYY-MM-DD` | off | only items on/after that day (midnight UTC); a full `YYYY-MM-DD HH:MM` works too |
| `--until YYYY-MM-DD` | off | only items on/before that day (through 23:59:59 UTC) |
| `--drop-undated` | off | also drop rows whose date the site did not print (they are kept by default) |

Examples:

```
python TapasCrawler.py --limit 5 --out quick.csv
```

The CSV is written UTF-8 with a BOM so Excel opens Korean/Chinese text correctly.

### Date filtering

Every row carries `post_created_time` (UTC), so a run can be limited to a window:

```
python TapasCrawler.py --days 7 --episodes 2        # comments from the last week
python TapasCrawler.py --days 30                   # the last month
python TapasCrawler.py --since 2026-11-01 --until 2026-11-15
```

`--days` and `--since` cannot be combined (pick one); `--until` works with either. `--limit` counts the rows that survive the filter, so `--days 7 --limit 60` is 60 recent rows, not 60 rows minus the old ones.

**Early stop.** Comments are requested with `sort=NEWEST`, so the pages are newest-first and pagination stops once 5 comments in a row are older than `--since` (one stray older comment — a pinned or re-ranked one — does not end it).

**Undated rows.** A row whose date the site never printed is kept, because a missing date is not evidence of an old item; the CLI reports how many such rows it kept, and `--drop-undated` drops them instead.

### Output schema

`post_detail, platform, post_like, post_created_time, post_source, genre, author, title, topic, language, post_id`

| HTML element | Column |
|--------------|--------|
| `.js-comment-body` | `post_detail` |
| `.writer__name` | `author` |
| `.writer__date` | `post_created_time` (date only) |
| `a#comment-like-<id>[data-cnt]` | `post_like` |
| `#comment-row-<id>` | `post_id` |
| episode URL | `post_source` |

`post_created_time` is **UTC** in `YYYY-MM-DD HH:MM:SS`.

### Notes and limits

* Dates are printed as `Nov 10, 2026`, so rows carry the calendar date at 00:00:00 UTC (no time of day is available).
* `post_like` is frequently `0` on new episodes - that is what the page shows, not a parse failure.
* Replies inside a comment (`View N replies`) are not expanded; only top-level comments are read.

`sort=NEWEST` was verified; the site also offers `TOP_COMMENT` and `OLDEST` (the sort names appear in its own `data-sort` attributes) - change the parameter if you want best-first.

### Tests

```
python -m tests.test_parsers
```

crawl() is exercised offline against `tests/fixtures/tapas_comments.json` (series page and episode title are faked too). No network is needed for the tests.

### Etiquette

The crawler waits 0.8 s between calls to the same host (1.5 s on rate-limited APIs) and backs off on `429/5xx`. Keep that pacing: the sites rate-limit by IP, and a fast loop gets the whole block page instead of data.

---

# 타파스 크롤러 — 타파스(tapas.io) 에피소드 댓글 크롤러

### 타파스 에피소드 댓글(본문·작성자·날짜·좋아요 수)을 사이트 자바스크립트가 호출하는 JSON 엔드포인트로 수집합니다.

**2026-11-27(UTC)** 한국 IP에서 일반 `requests`로, 로그인·API 키 없이 실제 테스트했습니다. `samples/tapas_sample.csv`에는 그 실행에서 나온 **실제 20행**의 결과가 들어 있습니다.

### 무엇을 수집하나

타파스에는 한국 웹툰이 영어권용으로 다시 연재되는 경우가 많고(예: 《바스커빌가의 혈견》), 그 댓글창이 독자 반응이 쌓이는 곳입니다.

### 동작 방식

**JSON 안에 HTML 조각**이 들어 있는 형태입니다. `data.html`에 댓글 목록이 렌더링되어 오고,
`data.pagination.has_next`로 다음 페이지를 판단합니다.

```
GET https://tapas.io/comment/<episode_id>?page=<n>&sort=NEWEST
    X-Requested-With: XMLHttpRequest
    Referer: https://tapas.io/episode/<episode_id>
```

* 댓글 하나는 `div.comment-row-wrap#comment-row-<id>`: `.writer__name`(작성자), `.writer__date`(날짜),
  `.js-comment-body`(본문), `a#comment-like-<id>[data-cnt]`(좋아요)
* **함정:** `/episode/<id>/comments?page=1`도 200 JSON을 주지만 내용은 빈 껍데기입니다. 실제 목록은 `/comment/<id>`에서만 옵니다.

### 설치

```
python -m pip install -r requirements.txt
```

`requests`, `beautifulsoup4`, `lxml` 세 개면 됩니다. 브라우저도, 계정도, 토큰도 필요 없습니다.

### 사용법

```
python TapasCrawler.py                          # 기본값 실행
python TapasCrawler.py --limit 50 --out my_run.csv
```

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `--series` | 바스커빌가의 혈견 | 시리즈 URL(`/series/<id>/info`), 여러 번 지정 가능 |
| `--episodes` | `1` | 시리즈당 회차 수 |
| `--pages` | `1` | 회차당 댓글 페이지 수 |
| `--limit` | `25` | 최대 행 수 |
| `--out` | `TapasCrawlerResults.csv` | 출력 CSV 경로 |
| `--days N` | 꺼짐 | 최근 N일만 (`7` = 지난 한 주, `30` = 지난 한 달) |
| `--since YYYY-MM-DD` | 꺼짐 | 이 날짜 이후(자정 UTC 기준)만; `YYYY-MM-DD HH:MM` 형식도 가능 |
| `--until YYYY-MM-DD` | 꺼짐 | 이 날짜 이전(23:59:59 UTC까지)만 |
| `--drop-undated` | 꺼짐 | 사이트가 날짜를 표시하지 않은 행도 버림(기본은 유지) |

CSV는 UTF-8(BOM)으로 저장되어 엑셀에서 한글·중국어가 깨지지 않습니다.

### 날짜 필터

모든 행에 `post_created_time`(UTC)이 있으므로 실행 범위를 기간으로 좁힐 수 있습니다.

```
python TapasCrawler.py --days 7 --episodes 2        # comments from the last week
python TapasCrawler.py --days 30                   # the last month
python TapasCrawler.py --since 2026-11-01 --until 2026-11-15
```

`--days`와 `--since`는 함께 쓸 수 없고(하나만), `--until`은 둘 중 어느 것과도 함께 쓸 수 있습니다. `--limit`은 필터를 통과한 행을 기준으로 셉니다. 즉 `--days 7 --limit 60`은 "최근 7일 안의 60행"입니다.

**조기 종료.** 댓글을 `sort=NEWEST`로 요청하므로 페이지가 최신순이고, `--since`보다 오래된 댓글이 5개 연속이면 페이지 넘김을 멈춥니다(고정·재정렬된 댓글 하나 정도로는 멈추지 않습니다).

**날짜 없는 행.** 사이트가 날짜를 표시하지 않은 행은 기본적으로 유지합니다. 날짜가 없다는 것은 오래된 항목이라는 증거가 아니기 때문입니다. CLI가 그런 행이 몇 개인지 알려 주고, `--drop-undated`를 주면 함께 버립니다.

### 출력 컬럼

`post_detail, platform, post_like, post_created_time, post_source, genre, author, title, topic, language, post_id`

`post_created_time`은 **UTC** 기준 `YYYY-MM-DD HH:MM:SS` 형식입니다.

### 주의사항

* 날짜가 `Nov 10, 2026` 형식이라 시각 없이 날짜만(00:00:00 UTC) 저장됩니다.
* 새 회차에서는 `post_like`가 `0`인 경우가 많은데, 페이지가 실제로 그 값을 표시하기 때문입니다.
* 댓글 안의 답글(`View N replies`)은 펼치지 않고 최상위 댓글만 수집합니다.

### 테스트

```
python -m tests.test_parsers
```

네트워크 없이 수집해 둔 fixture로 파서를 검증합니다.

### 수집 예절

같은 호스트에 0.8초 간격(속도 제한이 있는 API는 1.5초)을 두고, `429/5xx`에서는 백오프합니다.
사이트는 IP 기준으로 요청을 제한하므로 이 속도를 유지해 주세요. 빠르게 반복하면 데이터 대신 차단
페이지가 돌아옵니다.
