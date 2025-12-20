- **Endpoint:** `https://kick.com/mobile/login`
- **Method:** POST
- **Description:** Generate new bearer token with login
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/login.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/login.rb">File</a>

#### Request:
```json
{
  "code": <String | (never or null, idk)>,
  "email": <String>,
  "isMobileRequest": <Boolean>,
  "on_time_password": <String | (never or null, idk)>,
  "password": <String>
}
```

#### Response:
```json
{
  "token": <String>,
  "2fa_required": <Boolean>
}
```