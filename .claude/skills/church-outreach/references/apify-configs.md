# Apify Actor Configurations

## Google Maps: Compass Google Maps Scraper

**Actor ID:** `compass/crawler-google-places`
**Apify Store:** https://apify.com/compass/crawler-google-places
**Cost:** $2.10 per 1,000 places
**Rating:** 4.7 stars, 27K monthly users

### Start a run

```bash
curl -X POST "https://api.apify.com/v2/acts/compass~crawler-google-places/runs?token=$APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchStringsArray": ["church"],
    "locationQuery": "Nashville, TN",
    "maxCrawledPlacesPerSearch": 220,
    "language": "en",
    "includeWebResults": false,
    "maxImages": 0,
    "maxReviews": 0,
    "scrapeDirectories": false
  }'
```

Set `maxImages` and `maxReviews` to 0 to reduce cost — we only need basic place data.

### Poll for completion

```bash
curl "https://api.apify.com/v2/actor-runs/{run_id}?token=$APIFY_API_TOKEN"
```

Check `status` field. Wait until `"SUCCEEDED"` or `"FAILED"`.

### Fetch results

```bash
curl "https://api.apify.com/v2/datasets/{dataset_id}/items?token=$APIFY_API_TOKEN&format=json"
```

The `dataset_id` is in the run response under `defaultDatasetId`.

### Output field mapping

| Apify field | Our field |
|---|---|
| `placeId` | `place_id` (dedup key) |
| `title` | `church_name` |
| `website` | `website` |
| `address` | `address` |
| `city` | `city` |
| `state` | `state` (parse from address if not separate) |
| `phone` | `phone` |
| `categoryName` | verify contains "church" or "place of worship" |

### Search strategy for 200 churches/day

Each zip code search returns ~20-50 results. To get 200 unique churches:
- Search 10-15 zip codes per day
- Maintain `zip_cursor.json` tracking current position in the zip code list
- After each run, update the cursor

```json
{
  "zip_list_path": "zip_codes.json",
  "current_index": 45,
  "last_run": "2026-05-05"
}
```

### Filtering

Skip results where:
- `website` is empty or null
- `categoryName` doesn't contain "church", "worship", "chapel", "ministry", or "congregation"
- `placeId` already exists in `processed_churches.json`

---

## YouTube Search: ApiDojo YouTube Scraper

**Actor ID:** `apidojo/youtube-scraper`
**Apify Store:** https://apify.com/apidojo/youtube-scraper
**Cost:** $0.50 per 1,000 results ($0.0005/result)
**Model:** Pay per result — cheapest YouTube search option

### Start a run (batch search)

Batch multiple church searches into one actor run to minimize overhead:

```bash
curl -X POST "https://api.apify.com/v2/acts/apidojo~youtube-scraper/runs?token=$APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchKeywords": [
      "Grace Church The Good Shepherd sermon",
      "Hope Fellowship Living Water sermon",
      "Cornerstone Church Faithful sermon"
    ],
    "maxResults": 3,
    "searchType": "video"
  }'
```

### Output field mapping

| Apify field | Our field |
|---|---|
| `url` or `videoUrl` | `sermon_media_url` |
| `title` | verify matches sermon title |
| `channelName` | verify roughly matches church name |

### Matching logic

For each search result, verify the match:
1. Channel name contains a word from the church name (fuzzy match)
2. Video title contains the sermon title or series name
3. Take the first result that passes both checks
4. If no result passes, try the next result (up to 3)
5. If none match, this church has no YouTube — fall back to podcast link

### Cost optimization

- Only run YouTube search for churches where Step 2 found NO embedded YouTube link
- Batch all searches into a single actor run
- At ~50% fallback rate: 100 searches/day × $0.0005 = $0.05/day
