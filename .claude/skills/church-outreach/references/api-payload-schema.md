# Study Guide API — Payload Schema

The client's existing software accepts a sermon package and returns a study guide link.

## Endpoint

```
POST $STUDY_GUIDE_API_URL
Authorization: Bearer $STUDY_GUIDE_API_KEY
Content-Type: application/json
```

Replace `$STUDY_GUIDE_API_URL` and `$STUDY_GUIDE_API_KEY` with the actual values provided by the client.

## Request Body

```json
{
  "church_name": "Grace Church",
  "sermon_title": "The Good Shepherd",
  "sermon_date": "2026-05-04",
  "series_name": "Parables of Jesus",
  "pastor": "John Smith",
  "media_url": "https://youtube.com/watch?v=abc123",
  "series_artwork": "https://gracechurch.org/series-art.jpg",
  "church_logo": "https://gracechurch.org/logo.png"
}
```

### Required Fields

| Field | Type | Description |
|---|---|---|
| `church_name` | string | Name of the church |
| `sermon_title` | string | Title of the latest sermon |
| `sermon_date` | string | Date in YYYY-MM-DD format |

The API will reject requests missing any of these three fields.

### Optional Fields

| Field | Type | Description |
|---|---|---|
| `series_name` | string | Sermon series name |
| `pastor` | string | Name of the preaching pastor |
| `media_url` | string | YouTube or podcast link for the sermon |
| `series_artwork` | string | Image URL for the sermon series artwork |
| `church_logo` | string | Image URL for the church logo |

Better data = better study guide. Include all available optional fields.

## Response

```json
{
  "study_guide_link": "https://app.example.com/sg/x9k2"
}
```

The API may take 1-3 minutes to process the sermon and generate the study guide. Poll or wait for the response.

## Error Handling

| Status | Meaning | Action |
|---|---|---|
| 200 | Success | Extract `study_guide_link` |
| 400 | Missing required field | Log error, check payload, skip church |
| 401 | Invalid API key | Stop pipeline, alert user |
| 429 | Rate limited | Wait 30 seconds, retry |
| 500 | Server error | Retry once after 10 seconds, then skip |

## Rate Limiting

Default to 2 requests/second unless the client specifies otherwise. Respect any `Retry-After` headers.
