# Python RSS Feed Duplication: How to Dedupe with SQLite

RSS feeds and Google News re-publish the same story under different URLs —
tracking params, AMP mirrors, syndication copies. Poll every few minutes and
without deduplication you'll alert on the same article five times.

## The core problem

You can't just dedupe on the article title. Titles get truncated, re-cased,
or A/B-tested by the source. The one field that's stable enough to key on is
the canonical link — but even that needs hashing, because storing full URLs
as primary keys wastes space and makes lookups slower once your table grows
past a few thousand rows.

## A minimal seen-set in SQLite

This project's [`database.py`](../database.py) keeps a `seen_articles` table
keyed by a truncated SHA-1 hash of the URL:

```python
@staticmethod
def _url_hash(url):
    return hashlib.sha1((url or "").encode("utf-8")).hexdigest()[:16]

def is_seen(self, link):
    with sqlite3.connect(self.db_path) as conn:
        row = conn.execute(
            "SELECT 1 FROM seen_articles WHERE url_hash = ? LIMIT 1",
            (self._url_hash(link),)
        ).fetchone()
        return row is not None

def mark_seen(self, link, source, title):
    with sqlite3.connect(self.db_path) as conn:
        conn.execute("""
            INSERT OR IGNORE INTO seen_articles
            (url_hash, source, title, first_seen)
            VALUES (?, ?, ?, ?)
        """, (self._url_hash(link), source, title[:200], datetime.now().isoformat()))
        conn.commit()
```

Two things worth calling out:

- **`INSERT OR IGNORE`** makes `mark_seen` idempotent — safe to call even if
  two polling runs race on the same article.
- **A 16-char hash prefix** is enough entropy to avoid collisions at any
  realistic feed volume, while keeping the index small.

## Don't let the table grow forever

A watcher that runs every hour, every day, accumulates rows indefinitely if
you never clean up. `database.py` also exposes a pruning method:

```python
def prune_seen(self, max_age_days=7):
    cutoff = (datetime.now() - timedelta(days=max_age_days)).isoformat()
    with sqlite3.connect(self.db_path) as conn:
        cursor = conn.execute(
            "DELETE FROM seen_articles WHERE first_seen < ?",
            (cutoff,)
        )
        conn.commit()
        return cursor.rowcount
```

Run this on a schedule (or once per cron invocation) and the dedup table
stays bounded to whatever window of history you actually need to guard
against re-alerts.

## Where this fits in the full pipeline

Deduplication is stage 3 of a 4-stage filter pipeline in
[`filters.py`](../filters.py) — after a brand check and a freshness check,
before the keyword/LLM classification stage:

```python
# Stufe 3: URL-Deduplizierung
link = article.get("link", "")
if not link or db.is_seen(link):
    return None
```

Running dedup *before* the (comparatively expensive) LLM classification step
means you never pay for an LLM call on an article you've already processed.

This is the exact SQLite schema and pipeline used throughout the book
**Watch & Alert**, which walks through the full monitoring pipeline —
RSS ingestion, dedup, LLM classification, alerting — chapter by chapter.
Full guide: [watch-and-alert.de](https://watch-and-alert.de) (see Chapter 8).
