---
name: scrape-twitter-thread
description: Use when needing to ingest, scrape, or read a Twitter/X thread or tweet into the conversation. Covers login walls, JS rendering, and thread chain-walking.
---

# Scrape Twitter Thread

## Overview

Twitter/X is one of the hardest sites to scrape -- it's a JS-rendered SPA that gates thread replies behind login. The reliable path is **TwStalker** (a public Twitter mirror) via Firecrawl scrape, walking the self-reply chain tweet by tweet.

## When to Use

- User shares an `x.com` or `twitter.com` URL
- Need to ingest a thread, tweet, or replies into context
- Researching what someone posted on Twitter

## What Does NOT Work

| Approach | Why it fails |
|----------|-------------|
| `firecrawl scrape` on x.com | Firecrawl blocks Twitter entirely |
| Playwright on x.com | Login wall after first tweet; replies hidden |
| ThreadReaderApp | Requires login/cookies to unroll |
| xcancel / Nitter instances | Captchas or down |
| Twitter syndication API | Rate-limited, incomplete |

## The Technique: TwStalker + Chain-Walking

### Step 1: Scrape the root tweet via TwStalker

```bash
firecrawl scrape "https://twstalker.com/<user>/status/<tweet_id>" \
  --wait-for 3000 --only-main-content \
  -o .firecrawl/<user>-thread-root.md
```

This returns the root tweet plus the **next tweet in the thread chain** (visible as a second `@<user>` entry on the page). It also includes direct replies from other users.

### Step 2: Extract the next tweet ID

Each TwStalker page shows parent tweets above and the next self-reply below. Find the next tweet ID by searching for the OP's handle:

```bash
grep "General Reasoning @GenReasoning" .firecrawl/<user>-thread-root.md
```

The last match contains a link to the next status ID in the chain, e.g.:
```
status/2036412844460191885
```

### Step 3: Repeat until the thread ends

Scrape each subsequent tweet ID:

```bash
firecrawl scrape "https://twstalker.com/<user>/status/<next_id>" \
  --wait-for 3000 --only-main-content \
  -o .firecrawl/<user>-tweet-N.md
```

The thread ends when no new OP tweet appears beyond the current one, or the final tweet contains closing language.

### Step 4: Compile into a clean file

Combine all tweets into a single markdown file with numbered tweets, stripped of TwStalker chrome.

## Quick Reference

```
Root URL pattern:  https://twstalker.com/{user}/status/{tweet_id}
Firecrawl flags:   --wait-for 3000 --only-main-content
Chain signal:      grep for OP's "@handle" -- last match = next tweet link
End signal:        No new OP tweet ID beyond current one
Output:            Clean markdown with numbered tweets + notable replies
```

## Common Mistakes

- **Trying x.com directly first** -- skip it, go straight to TwStalker
- **Not using `--wait-for`** -- TwStalker needs JS render time
- **Only scraping the root** -- Twitter threads are self-reply chains; the root page only shows tweet 1-2, you must walk the chain
- **Forgetting `--only-main-content`** -- without it you get TwStalker navigation/footer noise

## Fallback: Firecrawl Cloud Browser

If TwStalker is down, use Firecrawl's cloud browser on x.com. You'll get the first tweet only (login wall blocks replies), but it's better than nothing:

```bash
firecrawl browser "open https://x.com/<user>/status/<id>"
firecrawl browser "snapshot" -o .firecrawl/tweet-snapshot.md
```
