- **Endpoint:** `https://kick.com/broadcasting/auth`
- **Method:** POST
- **Description:** Get auth token for private event in websocket
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/broadcasting/auth.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/broadcasting/auth.rb">File</a>

#### Request:
```json
{
  "channel_name": <String>,
  "socket_id": <String>
}
```

#### Response:
```json
{
  "auth": <String>
}
```