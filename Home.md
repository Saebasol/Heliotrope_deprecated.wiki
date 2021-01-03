# Heliotrope v3 API Docs

## BaseURL

``https://doujinshiman.ga/v3/api``

### Authorization

You can get approval for use through [Hiyobot](https://github.com/Saebasol/Hiyobot)

After entering the ``&api (purpose)`` command (You should simply write the purpose of using the API)  
Then wait for the administrator's approval.   
That's it!

If approved, add the following to the header. ``{"Authorization": "your_token"}``

### Proxy

[Image proxy](https://github.com/Saebasol/Heliotrope/wiki/API#proxy-1): ``GET /proxy/<shuffled_image_url:str>``

### Hitomi

[Get Galleyinfo](https://github.com/Saebasol/Heliotrope/wiki/API#galleryinfo): ``GET /hitomi/galleryinfo/<index:int>``

[Get Image info](https://github.com/Saebasol/Heliotrope/wiki/API#images): ``GET /hitomi/images/<index:int>``

[Get latest index list of Korean](https://github.com/Saebasol/Heliotrope/wiki/API#index): ``GET /hitomi/index``

[Get info](https://github.com/Saebasol/Heliotrope/wiki/API#info): ``GET /hitomi/info/<index:int>``

[Get Integrated info](https://github.com/Saebasol/Heliotrope/wiki/API#integrated): ``GET /hitomi/integrated/<index:int>``

[Get list](https://github.com/Saebasol/Heliotrope/wiki/API#list): ``GET /hitomi/list/<num:int>``