- **Endpoint:** `https://kick.com/current-viewers?ids[]=<livestream_id>`
- **Method:** GET
- **Description:** for get livestream_id is with <a href="https://github.com/titoinemb/self-kick-api/wiki/Get-informations-from-channel">channel informations</a>
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/api/current-viewers.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/api/viewers.rb">File</a>

#### Response:
```json
{
  "livestream_id": <Number>,
  "viewers": <Number>
}
```
