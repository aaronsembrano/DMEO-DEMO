---
name: church-outreach
description: Run a 7-step church outreach pipeline — Apify Google Maps discovery, Claude web scraping for staff + sermons, Apify YouTube search, study guide API, CSV merge, Instantly.ai upload, reply routing. Interactive build guide optimized for cost per church.
disable-model-invocation: true
allowed-tools: Read, Bash, Write, Edit, WebFetch, WebSearch
---

# Church Sermon Outreach Pipeline

Build and run a daily pipeline that emails 200 churches their latest sermon study guide. Scrape → enrich → API → CSV → send → route replies.

## Architecture

Pure Claude pipeline — no external orchestrator. Claude handles all logic directly.

```
Apify Google Maps → 200 churches with websites
    ↓
Claude WebFetch → scrape staff contacts, sermon details, IG, logo
    ↓
Apify YouTube (fallback) → resolve sermon media link
    ↓
POST study guide API → get study_guide_link back
    ↓
Merge into CSV → one row per staff email, sorted by IG followers
    ↓
Instantly.ai v2 API → upload leads, create campaign (draft)
    ↓
Instantly webhook → reply routing at church level (church_id grouping)
```

Schedule: Mon–Thu scraping. Monday morning upload to Instantly with full week loaded. 200 sends/day Mon–Fri, 3 follow-ups per contact.

## Prerequisites

Before starting, collect from the user:

1. **Apify API token** — needed for Google Maps + YouTube actors
2. **Instantly.ai API key** — for lead upload + campaign creation + reply routing
3. **Study guide API endpoint** — URL + auth token (or confirm using placeholder `$STUDY_GUIDE_API_URL`)
4. **Target region** — list of zip codes or metro areas to search for churches
5. **Processed churches log** — path to local JSON file for dedup (create if first run)

Store credentials as environment variables:
```
APIFY_API_TOKEN=...
INSTANTLY_API_KEY=...
STUDY_GUIDE_API_URL=...
STUDY_GUIDE_API_KEY=...
```

---

## Step 1: Source Discovery (Apify Google Maps)

Pull 200 target churches per day using the Compass Google Maps Scraper.

**Actor:** `compass/crawler-google-places`
**Cost:** $2.10 per 1,000 places (~$0.42/day for 200)

### How to run

Call the Apify API to start the actor run:

```bash
curl -X POST "https://api.apify.com/v2/acts/compass~crawler-google-places/runs" \
  -H "Authorization: Bearer $APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchStringsArray": ["church"],
    "locationQuery": "{zip_code_or_city_state}",
    "maxCrawledPlacesPerSearch": 220,
    "language": "en",
    "includeWebResults": false
  }'
```

Poll for completion, then fetch results from the dataset.

### Output fields to extract per church

| Field | Source |
|---|---|
| `place_id` | `placeId` — used as dedup key |
| `church_name` | `title` |
| `website` | `website` — skip church if blank |
| `address` | `address` |
| `city` | `city` |
| `state` | `state` |
| `phone` | `phone` |

### Dedup

Load the processed churches log (JSON file). Skip any church whose `place_id` already exists. After processing, append new entries.

### Zip code rotation

Maintain a `zip_cursor.json` with the current index into the zip code list. Each day, advance the cursor by however many zips were needed to fill 200 churches. Wrap around when the list is exhausted.

See [apify-configs.md](references/apify-configs.md) for full API call patterns.

---

## Step 2: Website Scrape (Claude WebFetch)

For each church with a website URL, fetch and parse the site to extract staff contacts, sermon details, Instagram presence, and branding.

### 2a. Check robots.txt

Before scraping, fetch `{website}/robots.txt`. If the paths below are disallowed for `*` or your user-agent, skip this church and log the reason.

### 2b. Find staff contacts

Try these paths in order: `/staff`, `/team`, `/leadership`, `/about`, `/our-team`, `/people`, `/ministers`.

Extract every staff member found:
- `first_name` — from displayed name
- `last_name` — from displayed name
- `email` — from mailto: links or displayed email addresses
- `title` — role or position (e.g. "Senior Pastor", "Worship Director")

If no emails found on any staff page, try the main page and contact page for a general email.

### 2c. Find latest sermon

Try these paths: `/sermons`, `/messages`, `/media`, `/watch`, `/sermon`, `/teaching`.

Extract the most recent sermon:
- `sermon_title` — the title of the latest sermon
- `series_name` — if part of a series
- `series_artwork` — image URL for the series
- `preaching_pastor` — who preached
- `sermon_date` — date of the sermon
- `youtube_embed` — if a YouTube iframe/embed is on the page, extract the video URL
- `podcast_link` — if an Apple Podcasts, Spotify, or RSS link is present

### 2d. Find Instagram

Search the page footer, header, and social links sections for an Instagram URL. Extract:
- `ig_handle` — the handle (e.g. `@gracechurch`)
- `ig_followers` — if visible on the linked profile (fetch the IG page to check)

### 2e. Church logo

Check for:
1. `og:image` meta tag
2. Logo image in the site header (look for `img` tags with class/id containing "logo")
3. Favicon as last resort

### Output per church

```json
{
  "church_id": "place_id_from_maps",
  "church_name": "Grace Church",
  "website": "https://gracechurch.org",
  "address": "123 Main St",
  "city": "Nashville",
  "state": "TN",
  "phone": "(615) 555-1234",
  "staff": [
    { "first_name": "John", "last_name": "Smith", "email": "john@gracechurch.org", "title": "Senior Pastor" }
  ],
  "sermon": {
    "title": "The Good Shepherd",
    "series": "Parables of Jesus",
    "series_artwork": "https://...",
    "pastor": "John Smith",
    "date": "2026-05-04",
    "youtube_embed": "https://youtube.com/watch?v=...",
    "podcast_link": null
  },
  "ig_handle": "@gracechurch",
  "ig_followers": 12400,
  "church_logo": "https://gracechurch.org/logo.png"
}
```

---

## Step 3: Resolve Sermon Media

Every church needs one media link to feed the API. Try in this order:

**Priority 1 — YouTube embed from website**
If Step 2c found a YouTube URL on the sermon page, use it. Done.

**Priority 2 — Apify YouTube search**
No embed? Run the ApiDojo YouTube Scraper:

```bash
curl -X POST "https://api.apify.com/v2/acts/apidojo~youtube-scraper/runs" \
  -H "Authorization: Bearer $APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchKeywords": ["{church_name} {sermon_title}"],
    "maxResults": 3,
    "searchType": "video"
  }'
```

Take the first result whose channel name roughly matches the church name. Cost: $0.0005/search.

**Priority 3 — Podcast link**
No YouTube anywhere? Use the podcast link from Step 2c.

**No media found → skip this church.** No media = no study guide. Log as `skip_reason: "no_media"`.

Batch the YouTube searches: collect all churches needing fallback, run them in a single Apify actor call with multiple search keywords to minimize API overhead.

See [apify-configs.md](references/apify-configs.md) for YouTube actor config.

---

## Step 4: Send to Study Guide API

POST the sermon package to the client's software. It generates the study guide and returns a link.

**Endpoint:** `$STUDY_GUIDE_API_URL`
**Auth:** Bearer token `$STUDY_GUIDE_API_KEY`

### Request body

```json
{
  "church_name": "Grace Church",
  "sermon_title": "The Good Shepherd",
  "sermon_date": "2026-05-04",
  "series_name": "Parables of Jesus",
  "pastor": "John Smith",
  "media_url": "https://youtube.com/watch?v=...",
  "series_artwork": "https://...",
  "church_logo": "https://gracechurch.org/logo.png"
}
```

Required: `church_name`, `sermon_title`, `sermon_date`. API rejects without these.
Optional but preferred: `series_name`, `pastor`, `media_url`, `series_artwork`, `church_logo`.

### Response (after processing)

```json
{
  "study_guide_link": "https://app.example.com/sg/x9k2"
}
```

The API may take a few minutes to process. Poll or wait for the response.

**Error handling:** Retry once after 10 seconds on failure. If still failing, log as `api_error` and skip this church.

See [api-payload-schema.md](references/api-payload-schema.md) for full schema details.

---

## Step 5: Merge into CSV

Each church becomes multiple rows — one per staff email. All rows for one church share the same sermon data, study guide link, and church_id.

### CSV columns

```
church_id, first_name, last_name, email, title, church_name, church_website, church_city, church_state, church_phone, sermon_title, sermon_series, sermon_pastor, sermon_date, sermon_media_url, study_guide_link, series_artwork_url, church_logo_url, ig_handle, ig_followers
```

### Example rows

```csv
grace-001,John,Smith,john@grace.org,Senior Pastor,Grace Church,https://gracechurch.org,Nashville,TN,(615) 555-1234,The Good Shepherd,Parables of Jesus,John Smith,2026-05-04,https://youtube.com/watch?v=abc,https://app.example.com/sg/x9k2,https://...,https://gracechurch.org/logo.png,@gracechurch,12400
grace-001,Sarah,Lee,sarah@grace.org,Worship Director,Grace Church,https://gracechurch.org,Nashville,TN,(615) 555-1234,The Good Shepherd,Parables of Jesus,John Smith,2026-05-04,https://youtube.com/watch?v=abc,https://app.example.com/sg/x9k2,https://...,https://gracechurch.org/logo.png,@gracechurch,12400
```

**Same church_id = treat as one unit.** If any contact at grace-001 responds, all grace-001 contacts pause.

### Sort order

Sort all rows by `ig_followers` DESC before writing. Higher follower count churches get priority placement in the Instantly send queue (Instantly sends in upload order).

### Output file

Write to `outreach-YYYY-MM-DD.csv` in the working directory.

See [csv-schema.md](references/csv-schema.md) for full column definitions.

---

## Step 6: Upload to Instantly.ai

Upload the CSV and create a campaign via the Instantly v2 API.

**Base URL:** `https://api.instantly.ai/api/v2`
**Auth:** API key as query param or header

### 6a. Create campaign

```
POST /campaigns
```

Include sequences with 1 initial email + 3 follow-ups (delays: 0, 3, 5, 7 days). The copy is pre-written by the client — use their templates with these merge fields:
- `{{first_name}}`
- `{{church_name}}`
- `{{sermon_title}}`
- `{{study_guide_link}}`

### 6b. Upload leads

```
POST /leads/bulk-create
```

Upload in batches of 1,000. Map custom fields from CSV columns. Include `church_id` as a custom field for reply routing.

### 6c. Set schedule

Configure: 200 sends/day, Monday–Friday, across all assigned inboxes.

### 6d. Leave as draft

Do NOT activate the campaign. Leave it for human review. Print the campaign URL.

See [instantly-campaign-config.md](references/instantly-campaign-config.md) for full API payloads.

---

## Step 7: Reply Routing

When any one person from a church responds, the entire church_id group gets marked and all remaining sequences pause immediately.

### The rule

One reply = whole church marked. All other staff at that church_id stop receiving follow-ups.

| Scenario | Action |
|---|---|
| **Positive reply** from anyone | Mark whole church_id as "Hot Lead." Pause all other staff sequences. Sales follows up with the responder. |
| **Negative reply** from anyone | Mark whole church_id as "Closed." Pause all other staff sequences. Suppress entire church from future sends. |
| **Zero replies** after 3 attempts (all staff) | Flag church as "New Angle Needed." Only flag if NO staff member responded across all attempts. |

### Implementation

Use Instantly's webhook for `reply_received` events. When a reply comes in:

1. Get the lead's `church_id` custom field
2. Classify the reply: positive / negative / ambiguous
3. Query all leads with the same `church_id` in this campaign
4. Update their status accordingly (pause sequences, set interest label)

Positive keywords: "interested", "tell me more", "schedule", "yes", "love to", "sounds good"
Negative keywords: "unsubscribe", "remove", "not interested", "stop", "no thanks"

---

## Cost Model

Target: **<$0.05 per church** at 200/day scale.

| Component | Cost/church | Daily (200) | Monthly (6,000) |
|---|---|---|---|
| Google Maps (Apify) | $0.0021 | $0.42 | $12.60 |
| Website scrape (Claude) | $0 | $0 | $0 |
| YouTube search (Apify, fallback only) | $0.0005 | ~$0.05 | ~$1.50 |
| Study Guide API | $0 | $0 | $0 |
| Instantly.ai | flat | flat | flat |
| **Total marginal** | **~$0.003** | **~$0.47** | **~$14.10** |

YouTube fallback estimated at ~50% of churches (those without embeds). Actual cost depends on embed rate.

See [cost-model.md](references/cost-model.md) for detailed breakdown.

---

## Logging & Error Handling

### Processed churches log

Maintain `processed_churches.json`:
```json
[
  { "place_id": "ChIJ...", "church_name": "Grace Church", "date": "2026-05-05", "status": "success" },
  { "place_id": "ChIJ...", "church_name": "Hope Fellowship", "date": "2026-05-05", "status": "skipped", "reason": "no_media" }
]
```

### Error isolation

A failure on one church must NEVER halt the pipeline. Process each church independently. Log errors and continue.

### Daily summary

After each run, print:
- Churches processed: X
- Churches skipped: X (with breakdown by reason)
- Staff contacts found: X
- Study guides generated: X
- CSV rows written: X
- Errors: X (with details)

---

## Build Order

Follow this sequence interactively with the user:

1. **Credentials** — Collect Apify token, Instantly key, study guide API endpoint
2. **Test Maps** — Run Apify Maps actor for 5 churches in one zip code
3. **Test scraping** — WebFetch those 5 church websites, extract staff + sermons
4. **Test YouTube** — Run Apify YouTube search for 2-3 churches missing embeds
5. **Test API** — POST one sermon package to the study guide API (or mock)
6. **Test CSV** — Generate a test CSV, verify column format and data
7. **Test Instantly** — Upload 5 leads as a draft campaign
8. **Scale 50** — Run the full pipeline on 50 churches, review quality
9. **Scale 200** — Full production run
10. **Schedule** — Set up daily cron or Claude loop for Mon–Thu execution

---

## References

- CSV column definitions: [csv-schema.md](references/csv-schema.md)
- Study Guide API spec: [api-payload-schema.md](references/api-payload-schema.md)
- Apify actor configs: [apify-configs.md](references/apify-configs.md)
- Instantly.ai API payloads: [instantly-campaign-config.md](references/instantly-campaign-config.md)
- Cost breakdown: [cost-model.md](references/cost-model.md)
