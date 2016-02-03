# fanout.io

## API

###  /realm/{realm-id}/publish/

```bash
POST /realm/{realm-id}/publish/ HTTP/1.1
Host: api.fanout.io
Authorization: Bearer [... auth token ...]
Content-Type: application/json

{
  "items": [
    {
      "channel": "mychannel",
      "http-response": {
        "body": "{\"hello\": \"world\"}\n"
      }
    }
  ]
}
```