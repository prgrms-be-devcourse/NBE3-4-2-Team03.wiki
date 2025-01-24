강아지 상태만 수정하기

PATH
----

[](#path)

`PUT : /api/`


Request Header
--------------

[](#request-header)

    Content-Type: application/json
    
    

Request Params
--------------

[](#request-params)

| params | Example | Description | Default |
| --- | --- | --- | --- |
| None | None | None | None |

Request Body
------------

[](#request-body)

| Key | Example | Description | Default |
| --- | --- | --- | --- |
| None | None | None | None |

Response
--------

[](#response)

**Example URL : {{BaseURL}}/api/dogs/detail/611219dcda587b36104d42e7/status**

> Success : 200

```json
{
    "data": {
        "status": "waiting",
        "kakaotalkId": [
            "kakaoTalk~"
        ],
        "phoneNumber": [
            "01012345678"
        ],
        "photos": [
            "https://takeus-test-bucket-01.s3.ap-northeast-2.amazonaws.com/image/dogs/2.jpg"
        ],
        "_id": "611219dcda587b36104d42e7",
        "user": "6110cc2ac50cff6c7c8b1e6e",
        "endingCountry": "캐나다",
        "endingAirport": "벤쿠버 국제공항 ",
        
    }
}
```

> dog를 찾을 수 없는 경우 : 404

```json
{
    "error": "Dog Not Found"
}
```

> Request Body의 status가 "waiting" 이나 "done"이 아닐 경우 : 400

```json
{
    "error": "Status is not valid"
}
```

> 토큰이 없거나 잘못된 경우 : 401

```json
{
    "error": "No token"
}
```

> 자신의 강아지가 아닐경우 : 403

```json
{
    "error": "Not authenticated"
}
```

> Server Error : 500

```json
{
    "error" : "Internal Server Error"
}
```