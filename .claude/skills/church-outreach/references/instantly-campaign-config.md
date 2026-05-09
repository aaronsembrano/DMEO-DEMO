# Instantly.ai v2 API — Campaign Configuration

Base URL: `https://api.instantly.ai/api/v2`
Auth: Include `api_key` as query parameter or `Authorization: Bearer $INSTANTLY_API_KEY` header.

## 1. Create Campaign

```
POST /campaigns
```

```json
{
  "name": "Church Outreach W{week_number} - {date}",
  "campaign_schedule": {
    "schedules": [
      {
        "days": { "1": true, "2": true, "3": true, "4": true, "5": true, "6": false, "0": false },
        "timezone": "America/Chicago",
        "timing": { "from": "08:00", "to": "17:00" }
      }
    ]
  },
  "daily_limit": 200,
  "sequences": [
    {
      "steps": [
        {
          "type": "email",
          "delay": 0,
          "variants": [
            {
              "subject": "{client_subject_line}",
              "body": "{client_email_body_with_merge_fields}"
            }
          ]
        },
        {
          "type": "email",
          "delay": 3,
          "variants": [
            {
              "subject": "Re: {client_subject_line}",
              "body": "{client_followup_1}"
            }
          ]
        },
        {
          "type": "email",
          "delay": 5,
          "variants": [
            {
              "subject": "Re: {client_subject_line}",
              "body": "{client_followup_2}"
            }
          ]
        },
        {
          "type": "email",
          "delay": 7,
          "variants": [
            {
              "subject": "Re: {client_subject_line}",
              "body": "{client_followup_3}"
            }
          ]
        }
      ]
    }
  ]
}
```

**Merge fields available in email body:**
- `{{first_name}}` — from CSV `first_name`
- `{{church_name}}` — from CSV `church_name`
- `{{sermon_title}}` — from CSV `sermon_title`
- `{{study_guide_link}}` — from CSV `study_guide_link`

Note: The email copy is pre-written by the client. Replace the placeholder strings above with their actual copy.

## 2. Upload Leads (Bulk)

```
POST /leads/bulk-create
```

Upload in batches of up to 1,000 leads per request.

```json
{
  "campaign_id": "{campaign_id}",
  "leads": [
    {
      "email": "john@gracechurch.org",
      "first_name": "John",
      "last_name": "Smith",
      "custom_variables": {
        "church_id": "grace-001",
        "church_name": "Grace Church",
        "sermon_title": "The Good Shepherd",
        "study_guide_link": "https://app.example.com/sg/x9k2",
        "ig_followers": "12400",
        "title": "Senior Pastor"
      }
    }
  ]
}
```

### Custom variable mapping from CSV

| CSV Column | Instantly Custom Variable |
|---|---|
| `church_id` | `church_id` |
| `church_name` | `church_name` |
| `sermon_title` | `sermon_title` |
| `study_guide_link` | `study_guide_link` |
| `ig_followers` | `ig_followers` |
| `title` | `title` |

## 3. Register Reply Webhook

```
POST /webhooks
```

```json
{
  "event_type": "reply_received",
  "webhook_url": "{your_webhook_endpoint}",
  "campaign_id": "{campaign_id}"
}
```

The webhook fires whenever any lead in the campaign receives a reply.

### Webhook payload (incoming)

```json
{
  "event_type": "reply_received",
  "lead": {
    "email": "john@gracechurch.org",
    "campaign_id": "...",
    "custom_variables": {
      "church_id": "grace-001"
    }
  },
  "reply": {
    "body": "This looks great, tell me more...",
    "subject": "Re: ...",
    "timestamp": "2026-05-06T14:30:00Z"
  }
}
```

## 4. Reply Routing — Pause Church Group

When a reply comes in, look up all leads with the same `church_id` and update them.

### List leads by church_id

```
POST /leads/list
```

```json
{
  "campaign_id": "{campaign_id}",
  "custom_variables": {
    "church_id": "grace-001"
  }
}
```

### Update lead interest status

For each lead in the church group:

```
PATCH /leads/{lead_id}/interest-status
```

```json
{
  "interest_status": "Hot Lead"
}
```

Or for negative replies:
```json
{
  "interest_status": "Not Interested"
}
```

### Pause lead sequences

```
POST /leads/{lead_id}/subsequence/pause
```

Call this for every lead in the church_id group EXCEPT the one who replied (they need their sequence active for the reply thread).

## 5. Campaign Status — Do NOT Auto-Activate

After creating the campaign and uploading leads, leave it in draft status. Print the campaign URL for human review:

```
Campaign created (DRAFT): https://app.instantly.ai/campaigns/{campaign_id}
Leads uploaded: {count}
Ready for review.
```
