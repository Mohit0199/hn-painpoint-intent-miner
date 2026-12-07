# HN Pain-Point & Buying-Intent Miner (OpenAI + Google Sheets)

An automated n8n workflow that mines **Hacker News** (`hn.algolia.com`) for real user pain points and buying-intent signals, scores them with **OpenAI (`gpt-4o-mini`)**, and logs high-signal content hooks and warm lead opportunities into **Google Sheets**.

No Hacker News API key or OAuth setup is required.

---

## How It Works

1. **Schedule / Manual Trigger** — Runs automatically every 12 hours (or on-demand via Manual Trigger).
2. **Workflow Config** — Defines target topics (default: `SaaS`, `marketing`, `automation`, `freelance`), posts per topic (`25`), score threshold (`7`), and your niche context.
3. **Pre-LLM Deduplication** — Reads existing `Post ID`s from Google Sheets before calling OpenAI so already-processed posts cost zero tokens.
4. **Loop & Fetch (`hn.algolia.com`)** — Queries Hacker News Algolia Search API (`story` & `ask_hn` tags) with 1-second rate-limit pacing and automatic retries.
5. **Noise Filter & Guard** — Filters out already-seen IDs and short/empty items; skips OpenAI cleanly if a topic has no new posts.
6. **OpenAI Scoring & Extraction (`gpt-4o-mini`)** — Evaluates each post on **Buying Intent (1–10)** and **Content Potential (1–10)**, then outputs structured JSON with a core pain point, verbatim quote, 3-second video/post hook, and non-spammy reply draft.
7. **Idempotent Google Sheets Upsert** — Writes items scoring `>= 7` using `Append or Update` matched on `Post ID` so re-runs never create duplicate rows.

---

## Google Sheet Setup

Create a Google Sheet (tab name: `Sheet1`) with these exact headers in **Row 1** (`A1:L1`):

| Column | Header |
|---|---|
| A | `Date` |
| B | `Subreddit` *(Topic)* |
| C | `Post ID` |
| D | `Category` |
| E | `Intent Score` |
| F | `Content Score` |
| G | `Core Pain Point` |
| H | `Exact User Quote` |
| I | `Suggested Video Hook` |
| J | `Helpful Reply Draft` |
| K | `Post URL` |
| L | `Status` |

---

## Import & Configure in n8n

1. In n8n, open a workflow → **Import from File** → select `Reddit Pain-Point & Intent Miner.json`.
2. Open **Read Existing Post IDs** and **Upsert Winner to Google Sheets**:
   - Connect your **Google Sheets OAuth2** credential.
   - Select your Spreadsheet and `Sheet1`.
3. Open **OpenAI: Score & Extract**:
   - Connect your **OpenAI API** credential.
4. *(Optional)* Open **Workflow Config** to customize `topics`, `postsPerTopic`, `minScoreThreshold`, and `nicheContext`.
5. Click **Execute** to test, then **Publish** to enable the 12-hour schedule.
