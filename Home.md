API 명세서 예시

PATH
----

[](#path)

`POST : /api/sellers`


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
|**companyName** : String(Required)| `컴퓨존` | 판매자 업체이름 | None |
|**id** : String(Required)| `asd123` | 판매자 아이디 | None |
|**password** : String(Required)| `1234` | 판매자 비밀번호 | None |
|**confirmPassword** : String(Required)| `1234` | 비밀번호 일치 확인 | None |
|**email** : String(Required)| `asd123@naver.com` | 판매자 이메일 | None |
|**verificationQuestion** : String(Required)| `당신의 첫 번째 애완동물 이름은 무엇인가요?` | 구매자 본인확인질문 | None |
|**verificationAnswer** : String(Required)| `뽀삐` | 구매자 본인확인 질문 답변 | None |


Response
--------

[](#response)


> Success : 201

```json
{
    "message": "회원가입이 성공적으로 완료되었습니다.",
}
```

> 잘못된 요청인 경우 : 400

```json
{
    "error": "입력한 내용을 다시 확인해주세요"
}
```

> 사용자 ID 또는 이메일이 중복되었습니다. : 409
```json
{
    "error": "사용자 ID 또는 이메일이 이미 존재합니다."
}
```

> Server Error : 500

```json
{
    "error" : "Internal Server Error"
}
```