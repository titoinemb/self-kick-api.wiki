- **Endpoint:** `https://kick.com/api/v2/message/send/<id>`
- **Method:** POST
- **Description:** 
- **Type:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/%40types/api/v2/message/send.d.ts">File</a>
- **Script example:** <a href="https://github.com/titoinemb/self-kick-api/blob/main/lib/api/v2/message/send.rb">File</a>

#### Request:
```json
{
  "status": {
    "error": <boolean>,
    "code": <number>,
    "message": <string>
  },
  "data": {
    "id": <string>,
    "chatroom_id": <number>,
    "content": <string>,
    "type": <"message" | "reply">,
    "created_at": <string>,
    "sender": {
      "id": <number>,
      "username": <string>,
      "slug": <string>,
      "identity": {
        "color": <string>,
        "badges": [
          {
            "type": <string>,
            "text": <string>,
            "count": <number | never>
          }
        ]
      },
      "metadata": {
        "message_ref": <string>
      }
    }
  },
  "metadata": {
    "original_message": {
      "id": <string>,
      "chatroom_id": <number>,
      "content": <string>,
      "type": <string>,
      "created_at": <string>,
      "sender": {
        "id": <number>,
        "username": <string>,
        "slug": <string>,
        "identity": {
          "color": <string>,
          "badges": [
            {
              "type": <string>,
              "text": <string>,
              "count": <number | never>
            }
          ]
        }
      },
      "metadata": {
        "message_ref": <string>
      }
    },
    "original_sender": {
      "id": <number>,
      "username": <string>,
      "slug": <string>,
      "identity": {
        "color": <string>,
        "badges": [
          {
            "type": <string>,
            "text": <string>,
            "count": <number | never>
          }
        ]
      }
    },
    "message_ref": <string>
}
```

#### Response:
```json
{
  "content": <string>,
  "type": <"message" | "reply">,
  "metadata": {
    {
      "original_message": {
        "content": <string>,
        "id": <string>
      },
      "original_sender": {
        "id": <number>,
        "username": <string>
      }
    }
  }
}
```