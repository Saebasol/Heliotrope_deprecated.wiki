# Api

## About

Get the current state of Heliotrope.

### Path

``/about`` ``/v4/api path is not required``

### Query Parameters

**json** ``bool`` ``Optional``

Receive response in json format.

### **GET**

#### Response

##### 200

```html
html
```

```json5
{
    "last_checked_time": "(UTC) 2021-06-02 12:57:01.312032",
    "last_mirrored_time": "(UTC) 2021-06-02 11:57:01.254476",
    "new_item": "3",
    "server_status": "idle" // mirroring
}
```

***

## Proxy

Show the image by proxying it

### Path

``/proxy``

#### Path Parameters

**shuffled_url** ``string`` ``Required``

[URLs shuffled by that rule](https://github.com/Saebasol/Heliotrope/blob/9654a0132d8181cd78384f4ee4ca270e5427b6f1/heliotrope/utils/shuffle.py#L6)

### **GET**

#### Response

##### 200

```image
image_bytes (chucked)
```

##### 400

```json
{
    "status": 400,
    "message": "bad_request"
}
```

***

## Count

Shows the most requested works after sorting

### Path

``/count``

#### Headers

**"hiyobot"**  ``string`` ``Required``

### **GET**

#### Response

##### 200

```json
{
    "total": 1,
    "list": [
        {
            "index": 1570712,
            "title": "title",
            "count": 1
        }
    ],
    "status": 200
}
```

##### 404

```json
{
    "status": 404, 
    "message": "not_found"
}
```

##### 403

```json
{
    "status": 403,
    "message": "not_authorized"
}
```

### **POST**

#### Body

```json
{
    "index": 1570712
}
```

#### Response

##### 200

```json
{
    "status": 200
}
```

##### 400

```json
{
    "status": 400,
    "message": "bad_request"
}
```
##### 403

```json
{
    "status": 403,
    "message": "not_authorized"
}
```
