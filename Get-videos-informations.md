- **Endpoint:** `https://kick.com/api/v1/video/<uuid>`
- **Method:** GET
- **Description:** get video/vods informations
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/api/v1/video.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/api/v1/video.rb">File</a>

#### Response:
```json
{
  "id": <Number>,
  "live_stream_id": <Number>,
  "slug": <String or null>,
  "thumb": <String or null>,
  "s3": <String or null>,
  "trading_platform_id": <null>,
  "created_at": <String>,
  "updated_at": <String>,
  "uuid": <String>,
  "viewers": <Number>,
  "deleted_at": <String or null>,
  "id_pruned": <Boolean>,
  "is_private": <Boolean>,
  "status": <String>,
  "source": <String>,
  "livestream": {
    "id": <Number>,
    "slug": <String>,
    "channel_id": <Number>,
    "created_at": <String>,
    "session_title": <String>,
    "is_live": <Boolean>,
    "risk_level_id": <null>,
    "start_time": <String>,
    "source": <null>,
    "twitch_channel": <null>,
    "duration": <Number>,
    "language": <String>,
    "is_mature": <Boolean>,
    "viewer_count": <Number>,
    "tags": [<String>],
    "thumbnail": <String>,
    "channel": {
      "id": <Number>,
      "user_id": <Number>,
      "slug": <String>,
      "is_banned": <Boolean>,
      "playback_url": <String>,
      "name_updated_at": <String>,
      "vod_enabled": <Boolean>,
      "subscription_enabled": <Boolean>,
      "is_affiliate": <Boolean>,
      "followersCount": <Number>,
      "user": {
        "profilepic": <String>,
        "bio": <String>,
        "twitter": <String or null>,
        "facebook": <String or null>,
        "instagram": <String or null>,
        "youtube": <String or null>,
        "discord": <String or null>,
        "tiktok": <String or null>,
        "username": <String or null>
      },
      "can_host": <Boolean>,
      "verified": {
        "id": <Number>,
        "channel_id": <Number>,
        "created_at": <String>,
        "updated_at": <String>
      }
    },
    "categories": [
      {
        "id": <Number>,
        "category_id": <Number>,
        "name": <String>,
        "slug": <String>,
        "tags": [<String>],
        "description": <String or null>,
        "deleted_at": <String or null>,
        "is_mature": <Boolean>,
        "is_promoted": <Boolean>,
        "viewers": <Number>,
        "is_fallback": <Boolean>,
        "category": {
          "id": <Number>,
          "name": <String>,
          "slug": <String>,
          "icon": <String>
        }
      }
    ]
  }
}
```