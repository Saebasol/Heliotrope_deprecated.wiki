# Proxy

Hitomi and pixiv image proxying

Method: ``GET``

URL: ``https://doujinshiman.ga/v3/api/proxy/<shuffled_image_url:str>``

## Responses

### 200 OK

```
image_bytes
```

### 400 Bad Request

```json
{"statua": 400, "message": "bad_request"}