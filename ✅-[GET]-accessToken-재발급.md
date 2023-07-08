## [GET] accessToken 재발급
<br>
<br>


| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /auth/refresh | accesstoken이 만료되어 데이터를 응답받지 못할 경우 토큰 재발급 |



<br>
<br>



### Request Header

```
{
  "accesstoken" : 로그인했을 때 받은 토큰 보내주시면 됩니다.
  "refreshtoken" : 얘도 같이 보내주시면 됩니다.
}
```


<br>
<br>


### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "새로운 토큰이 생성되었습니다.",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjM3LCJpZCI6Im5ld2lkZ2FuemkiLCJpYXQiOjE2ODg3NjIxMDIsImV4cCI6MTY4ODc2NTcwMiwiaXNzIjoidGFrYSJ9.LCuVXDk936K45m5ttZgXj2ZYj8gT42Z_9_YLfZDp9x4"
    }
}
```

**ㅤ**

<br>

<b> < Fail >

1. 토큰 누락

```json
{
    "status": 400,
    "success": false,
    "message": "토큰 값이 없습니다."
}
```

2. 토큰 에러 - 경우에 따라 message 변경 / refreshtoken도 만료되었을 경우 재로그인 해야 함

```json
{
    "status": 500,
    "success": false,
    "message": "토큰 값이 만료되었습니다.", "유효하지 않은 토큰값입니다.", "오류가 발생했습니다."
}
```