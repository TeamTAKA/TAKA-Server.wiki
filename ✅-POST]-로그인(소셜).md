## [POST] 로그인(소셜)

<br>
<br>

![social login](https://github.com/TeamTAKA/TAKA-Server/assets/55133871/3a44663f-475a-46ad-9964-6383d1d3109f)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /auth/social | 소셜 로그인 - 회원 정보 있을 경우 로그인, 없을 경우 회원 가입 후 로그인 |



<br>
<br>



### Request Header

```
{
 "Content-Type": "application/json"
}
```


<br>
<br>




### Request Body

```javascript
{
    "snsId" : STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* snsId : 카카오 소셜로그인 API에서 반환하는 계정별 고유 번호


<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjM3LCJpZCI6Im5ld2lkZ2FuemkiLCJpYXQiOjE2ODg3NjIxMDIsImV4cCI6MTY4ODc2NTcwMiwiaXNzIjoidGFrYSJ9.LCuVXDk936K45m5ttZgXj2ZYj8gT42Z_9_YLfZDp9x4",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjM3LCJpZCI6Im5ld2lkZ2FuemkiLCJpYXQiOjE2ODg3NjIxMDIsImV4cCI6MTY4OTM2NjkwMiwiaXNzIjoidGFrYSJ9.cEEy4zRENTmF0yVe_qJGc602WJnjBer28OxIZ4E1nRw"
    }
}
```

**ㅤ**

<br>

<b> < Fail >

1. 데이터 누락

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

2. 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 에러"
}
```