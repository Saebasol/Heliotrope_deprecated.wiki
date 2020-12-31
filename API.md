# API

## Proxy

### Proxy

Hitomi and pixiv image proxying

Method: ``GET``

URL: ``https://doujinshiman.ga/v3/api/proxy/<shuffled_image_url:str>``

#### Response

##### 200 OK

```
image_bytes
```

##### 400 Bad Request

```json
{"statua": 400, "message": "bad_request"}
```

## Hitomi

### Galleryinfo

Get Hitomi galleryinfo

Method: ``GET``

URL: ``https://doujinshiman.ga/v3/api/hitomi/galleryinfo/<index:int>``

#### Response

##### 200 OK

```json5
{
    "status": 200,
    "language_localname": str,
    "language": str,
    "date": str,
    "files": [
        {
            "width": int,
            "hash": str,
            "haswebp": int, // like bool 0 or 1
            "hasavifsmalltn": int, // like bool 0 or 1
            "name": str,
            "height": int,
            "hasavif": int // like bool 0 or 1
        },
        ...
    ],
    "tags": [
        {
            "value": str,
            "url": str
        },
        ...
    ],
    "japanese_title": str, // If not, it will be null
    "title": str,
    "id": str,
    "type": str
}

```

##### 404 Not Found

```json
{"status": 404, "message": "not_found"}
```

### Images

Get Hitomi image info

Method: ``GET``

URL: ``https://doujinshiman.ga/v3/api/hitomi/images/<index:int>``

#### Response

##### 200 OK

```json5
{
    "status": 200,
    "images": [
        {
            "url": str // shuffled_image_url
        },
        ...
    ]
}
```

##### 404 Not Found

```json
{"status": 404, "message": "not_found"}
```

### Index

Get latest Hitomi index list of Korean

Method: ``GET``

URL: ``https://doujinshiman.ga/v3/api/hitomi/index``

#### Response

##### 200 OK

```json5
[
    int,
    ...
]
```

