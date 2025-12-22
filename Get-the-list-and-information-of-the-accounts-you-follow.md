- **Endpoint:** `https://web.kick.com/api/v1/channels/followed`
- **Method:** GET
- **Description:** Get the list and information of the accounts you follow
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/api/v2/channels/followed.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/api/v2/channel/followed.rb">File</a>

#### Response:
```json
[
  "is_live": <Boolean>,
  "profile_picture": <String>,
  "channel_slug": <String>,
  "viewer_count": <Number>,
  "category_name": <String>,
  "user_username": <String>,
  "session_title": <Null | String>

]
```