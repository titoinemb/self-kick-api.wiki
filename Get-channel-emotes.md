- **Endpoint:** `https://kick.com/emotes/<name>`
- **Method:** GET
- **Description:** get channel emotes
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/api/emotes.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/api/emotes.rb">File</a>

#### Response:
```json
{
  "response": [
    {
      "id": <Number>,
      "user_id": <Number>,
      "slug": <String>,
      "is_banned": <Boolean>,
      "playback_url": <String>,
      "name_updated_at": <String or null>,
      "vod_enabled": <Boolean>,
      "subscription_enabled": <Boolean>,
      "is_affiliate": <Boolean>,
      "emotes": [
        {
          "id": <Number>,
          "channel_id": <Number or null>,
          "name": <String>,
          "subscribers_only": <Boolean>
        }
      ],
      "can_host": <Boolean>,
      "user": {
        "id": <Number>,
        "username": <String>,
        "agreed_to_terms": <Boolean>,
        "email_verified_at": <String>,
        "bio": <String>,
        "country": <String or null>,
        "state": <String or null>,
        "city": <String or null>,
        "instagram": <String>,
        "twitter": <String>,
        "youtube": <String>,
        "discord": <String>,
        "tiktok": <String>,
        "facebook": <String>,
        "gender": <String or null>
      }
    },
    {
      "name": <String>,
      "id": <String>,
      "emotes": [
        {
          "id": <Number>,
          "channel_id": <Number or null>,
          "name": <String>,
          "subscribers_only": <Boolean>
        }
      ]
    },
    {
      "name": <String>,
      "id": <String>,
      "emotes": [
        {
          "id": <Number>,
          "channel_id": <Number or null>,
          "name": <String>,
          "subscribers_only": <Boolean>
        }
      ]
    }
  ]
}
```