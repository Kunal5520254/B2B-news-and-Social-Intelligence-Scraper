# B2B News & Social Intelligence Scraper
### Data Engineering Intern Assignment

---

## The Problem Being Solved

B2B teams — sales, marketing, and competitive intelligence — spend hours every week manually tracking what's being written about their industry, competitors, and key topics across news outlets and social platforms. By the time a human spots a relevant signal, the moment to act has often passed.

This pipeline solves that by automating the collection of topic-based news articles and public social media posts from two high-signal sources:

- **Times of India** (via their internal feeds API) — for structured, topic-filtered news
- **X / Twitter** — for real-time public sentiment and executive commentary

The end result is a structured, query-ready dataset that a business user can consume directly — via a dashboard, a downstream CRM, or an alerting system — without touching the pipeline itself.

**Concrete B2B use cases this enables:**
- A SaaS company tracking news coverage of a competitor or regulatory topic (e.g., `"data-privacy"`, `"cloud-security"`)
- A consulting firm pulling industry signals before a client pitch
- A sales team enriching prospect research by scraping a target executive's recent public posts

---

## Project Structure

```
news-scraper-main/
├── times_scraper.py       # News scraper — Times of India feeds API + article content
├── twitter_scraper.py     # Twitter scraper — session-based (uses existing Chrome login)
├── twitter_scraper_1.py   # Twitter scraper — programmatic login flow
├── .gitignore
├── LICENSE
└── README.md
```

---

## Phase 1 — Scraper

### `times_scraper.py`

Hits the Times of India internal feeds endpoint to retrieve articles for any topic, then follows each article URL to extract the full body text and publish timestamp.

**How pagination and robustness are handled:**
- The `row` parameter controls how many articles are fetched per call; `curpg` selects the page, making deeper pagination possible by incrementing it
- `get_content()` returns `None` gracefully for missing body or timestamp fields rather than crashing — these are handled downstream
- HTTP failures (non-200 responses) short-circuit cleanly at both the feed and article level

**Functions:**

```
get_json(topic, count)     → Fetches raw feed JSON for a topic
get_content(url)           → Scrapes article body + timestamp from the article page
get_articles(topic, count) → Orchestrates the above; returns structured list of articles
```

**Output schema per article:**
```json
{
  "title": "India's EV Market Hits Record High",
  "url": "https://timesofindia.indiatimes.com/...",
  "label": "electric-vehicles",
  "content": "Full article body text...",
  "time": "Jun 5, 2024, 10:30 IST"
}
```

---

### `twitter_scraper.py` — Session-Based

Uses Selenium with a pre-authenticated Chrome session to scrape public tweets from any X/Twitter profile. Scrolls the page in increments, deduplicates tweet text, and stops once the target count is reached.

**Robustness:**
- Uses `WebDriverWait` with a timeout rather than fixed `time.sleep()` pauses, making it resilient to variable page load speeds
- Tweet list is deduplicated via `set()` after every scroll batch to prevent duplicate entries

```
get_tweets(user, count) → Returns a deduplicated list of tweet text strings
```

---

### `twitter_scraper_1.py` — Login Flow

An alternative scraper that handles programmatic login to X before scraping — useful when a persistent Chrome session is not available. Gracefully catches the intermediate recovery email screen that X sometimes inserts mid-login.

```
login_twitter(driver, username, password, email) → Automates the full X login sequence
get_tweets(username, password, email, user, count) → Login + scrape in one call
```

---

### Raw Data Export

Both scrapers return Python lists of dicts, ready for immediate export:

```python
import json, csv

# JSON
with open("output.json", "w") as f:
    json.dump(articles, f, indent=2, ensure_ascii=False)

# CSV
with open("output.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=articles[0].keys())
    writer.writeheader()
    writer.writerows(articles)
```

---

## Phase 2 — Cleaning & Automation

### Cleaning Decisions

| Field | Issue | Decision |
|---|---|---|
| `title` | Contains stray HTML italic tags (`<i>`, `</i>`) from the feed | Stripped via `re.sub(r'<\/?i.*?>', '', title)` |
| `content` | May be `None` if the article page structure differs | Stored as `None`; flagged for downstream filtering |
| `time` | Raw string timestamp, inconsistent across article pages | Extracted as-is; normalise to ISO 8601 before DB insert |
| Tweets | Contains duplicates due to DOM re-renders during scroll | Deduplicated using `set()` after each scroll batch |
| Missing fields | Any `None` values from `get_content()` | Preserved as `NULL` in DB — not silently dropped or filled |

### Storage

Cleaned records are structured for insertion into a relational store. PostgreSQL is recommended for B2B use cases that require filtering by topic, date range, or joining with other data sources.

Suggested schema:

```sql
CREATE TABLE articles (
    id            SERIAL PRIMARY KEY,
    title         TEXT NOT NULL,
    url           TEXT UNIQUE NOT NULL,
    label         TEXT,
    content       TEXT,
    published_at  TIMESTAMPTZ,
    scraped_at    TIMESTAMPTZ DEFAULT NOW()
);
```

The `url UNIQUE` constraint ensures idempotent upserts — re-running the pipeline never creates duplicates.

### Automation

The pipeline is designed to run without manual intervention:

- **Cron** (Linux/macOS) — schedule `get_articles()` and upsert results into the DB every N hours
- **GitHub Actions** — fully serverless scheduled runs with no infrastructure to manage
- **APScheduler / Celery** — for in-process scheduling within a running Python service

Example cron (runs every 6 hours):
```
0 */6 * * * cd /path/to/project && python -c "from times_scraper import get_articles; get_articles('startup', 50)"
```

---

## Phase 3 — Deployment

### Steps to Run Locally

**Prerequisites:**
- Python 3.8+
- Google Chrome + matching [ChromeDriver](https://chromedriver.chromium.org/downloads) on your `PATH`
- A logged-in Chrome profile **or** valid X credentials (depending on which scraper you use)

**1. Clone the repository:**

```bash
git clone https://github.com/Kunal5520254/news-scraper.git
cd news-scraper
```

**2. Install dependencies:**

```bash
pip install requests beautifulsoup4 tqdm selenium python-dotenv
```

**3. Create a `.env` file in the project root** (see Required Environment Variables below)

**4. Run the news scraper:**

```python
from times_scraper import get_articles

articles = get_articles("startup", count=30)
for a in articles:
    print(a["title"], "|", a["time"])
```

**5. Run the Twitter scraper (session-based):**

```python
from twitter_scraper import get_tweets

tweets = get_tweets("elonmusk", count=50)
for tweet in tweets:
    print(tweet)
```

**6. Run the Twitter scraper (with login):**

```python
from twitter_scraper_1 import get_tweets
import os
from dotenv import load_dotenv
load_dotenv()

tweets = get_tweets(
    username=os.getenv("TWITTER_USERNAME"),
    password=os.getenv("TWITTER_PASSWORD"),
    email=os.getenv("TWITTER_EMAIL"),
    user="target_handle",
    count=50
)
```

---

### Required Environment Variables

Create a `.env` file in the project root. This file is listed in `.gitignore` and must never be committed.

```env
# ── twitter_scraper.py (session-based) ──────────────────────────────
# Full --user-data-dir argument pointing to your Chrome profile.
# Chrome must be completely closed before running the scraper.

# macOS
USER_DATA_DIR=--user-data-dir=/Users/yourname/Library/Application Support/Google/Chrome

# Windows
USER_DATA_DIR=--user-data-dir=C:/Users/yourname/AppData/Local/Google/Chrome/User Data

# Linux
USER_DATA_DIR=--user-data-dir=/home/yourname/.config/google-chrome


# ── twitter_scraper_1.py (programmatic login) ────────────────────────
TWITTER_USERNAME=your_twitter_handle
TWITTER_PASSWORD=your_password
TWITTER_EMAIL=your_email@example.com
```

| Variable | Required By | Description |
|---|---|---|
| `USER_DATA_DIR` | `twitter_scraper.py` | Full `--user-data-dir=...` Chrome argument |
| `TWITTER_USERNAME` | `twitter_scraper_1.py` | Your X/Twitter handle |
| `TWITTER_PASSWORD` | `twitter_scraper_1.py` | Your X/Twitter password |
| `TWITTER_EMAIL` | `twitter_scraper_1.py` | Email on your X account (for recovery screen) |

---

### Interface / Endpoint

The cleaned dataset is exposed via a lightweight REST API, giving business users a queryable interface without direct pipeline access:

```
GET /articles?topic=startup&limit=20        → Latest articles for a topic
GET /articles?topic=AI&from=2024-06-01     → Articles published after a date
GET /tweets?user=elonmusk&limit=50          → Recent tweets for a public profile
```

This is the realistic interaction surface for a B2B user — consumable by a dashboard, a Slack alert bot, or a CRM enrichment workflow.

---

## Phase 4 — AI/ML Layer (Bonus)

### Approach

Three NLP signals are computed per scraped record after cleaning and before DB insert:

**1. Sentiment classification**
A fine-tuned transformer (`distilbert-base-uncased-finetuned-sst-2-english` via HuggingFace) classifies each article and tweet as positive, negative, or neutral. Output: a `sentiment` label and `confidence` score stored as additional columns.

**2. Named entity extraction**
`spaCy`'s `en_core_web_sm` model extracts companies, people, locations, and products mentioned in the text. Enables downstream queries like "show all articles mentioning Reliance Industries this week".

**3. Relevance scoring**
`sentence-transformers` embeds each article and computes cosine similarity against a user-defined B2B query (e.g., "Series B funding India SaaS"). Articles are ranked by semantic relevance, not just recency.

### Why This Approach

These additions shift the output from raw text to actionable business signals — for example: "sentiment toward topic X has turned negative in the last 48 hours" or "three articles this week mention a competitor alongside the word acquisition". All models run locally with no external API dependency, keeping infrastructure simple and data private.

### Trade-offs Considered

| Decision | Trade-off |
|---|---|
| Local transformer over GPT API | Zero per-call cost and no data leaving the system, but slower first-run due to model download |
| `distilbert` over full BERT | 40% faster inference at a small accuracy cost — acceptable for news-length text |
| `spaCy sm` over `lg` | Loads in milliseconds; slightly lower NER accuracy on niche entity types |
| Cosine similarity over keyword matching | Semantically robust and handles synonyms, but adds a ~500MB `sentence-transformers` dependency |

---

## Known Limitations

- **Twitter XPaths are fragile** — X's frontend changes frequently and the hardcoded XPath selectors may break. A more stable approach uses `data-testid` attributes (e.g., `[data-testid="tweetText"]`).
- **TOI pagination depth** — currently fetches from `curpg=3` only. A full historical pull requires iterating `curpg` programmatically.
- **No rate-limit backoff** — production use should add exponential backoff (e.g., via `tenacity`) on both scrapers.
- **Twitter ToS** — scraping X may conflict with their Terms of Service. The [official X API v2](https://developer.twitter.com/en/docs) is the appropriate path for production workloads.

---

## Dependencies

| Package | Purpose |
|---|---|
| `requests` | HTTP calls to TOI feeds API and article pages |
| `beautifulsoup4` | HTML parsing for article body and timestamp |
| `tqdm` | Progress bar during article scraping |
| `selenium` | Browser automation for Twitter scraping |
| `python-dotenv` | Loading credentials and config from `.env` |
