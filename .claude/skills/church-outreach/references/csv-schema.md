# CSV Schema — Church Outreach Pipeline

One row per staff email. All rows for the same church share identical church-level and sermon-level data.

## Columns

| Column | Type | Required | Description | Example |
|---|---|---|---|---|
| `church_id` | string | yes | Unique church identifier (Google Maps place_id or slug) | `grace-001` |
| `first_name` | string | yes | Staff member first name | `John` |
| `last_name` | string | yes | Staff member last name | `Smith` |
| `email` | string | yes | Staff member email | `john@gracechurch.org` |
| `title` | string | no | Staff role or position | `Senior Pastor` |
| `church_name` | string | yes | Church display name | `Grace Church` |
| `church_website` | string | yes | Church website URL | `https://gracechurch.org` |
| `church_city` | string | yes | City | `Nashville` |
| `church_state` | string | yes | State (2-letter) | `TN` |
| `church_phone` | string | no | Church phone number | `(615) 555-1234` |
| `sermon_title` | string | yes | Latest sermon title | `The Good Shepherd` |
| `sermon_series` | string | no | Series name if applicable | `Parables of Jesus` |
| `sermon_pastor` | string | no | Who preached | `John Smith` |
| `sermon_date` | date | yes | Sermon date (YYYY-MM-DD) | `2026-05-04` |
| `sermon_media_url` | string | yes | YouTube or podcast link | `https://youtube.com/watch?v=abc` |
| `study_guide_link` | string | yes | Link returned by study guide API | `https://app.example.com/sg/x9k2` |
| `series_artwork_url` | string | no | Series artwork image URL | `https://...` |
| `church_logo_url` | string | no | Church logo image URL | `https://gracechurch.org/logo.png` |
| `ig_handle` | string | no | Instagram handle | `@gracechurch` |
| `ig_followers` | integer | no | Instagram follower count (for priority sorting) | `12400` |

## Sort Order

Sort all rows by `ig_followers` DESC before writing. Churches with higher follower counts get priority placement in the Instantly send queue.

## Grouping Rule

All rows sharing the same `church_id` are treated as one unit for reply routing. If any contact at a given `church_id` replies, all other contacts at that `church_id` pause.

## File Naming

`outreach-YYYY-MM-DD.csv` — one file per daily run.

## Example

```csv
church_id,first_name,last_name,email,title,church_name,church_website,church_city,church_state,church_phone,sermon_title,sermon_series,sermon_pastor,sermon_date,sermon_media_url,study_guide_link,series_artwork_url,church_logo_url,ig_handle,ig_followers
grace-001,John,Smith,john@grace.org,Senior Pastor,Grace Church,https://gracechurch.org,Nashville,TN,(615) 555-1234,The Good Shepherd,Parables of Jesus,John Smith,2026-05-04,https://youtube.com/watch?v=abc,https://app.example.com/sg/x9k2,https://gracechurch.org/art.jpg,https://gracechurch.org/logo.png,@gracechurch,12400
grace-001,Sarah,Lee,sarah@grace.org,Worship Director,Grace Church,https://gracechurch.org,Nashville,TN,(615) 555-1234,The Good Shepherd,Parables of Jesus,John Smith,2026-05-04,https://youtube.com/watch?v=abc,https://app.example.com/sg/x9k2,https://gracechurch.org/art.jpg,https://gracechurch.org/logo.png,@gracechurch,12400
hope-002,Tom,Reed,pastor@hope.org,Lead Pastor,Hope Fellowship,https://hopefellowship.org,Austin,TX,(512) 555-5678,Living Water,Gospel of John,Tom Reed,2026-05-03,https://youtube.com/watch?v=def,https://app.example.com/sg/p4m7,,,@hopefellowship,3200
```
