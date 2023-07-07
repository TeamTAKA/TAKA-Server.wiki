## [POST] 로그인(일반)

<br>
<br>

![로그인](https://user-images.githubusercontent.com/55133871/137658272-efa2fb4f-c913-4c3e-97e4-2ca0e924fb2c.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /auth/login | 로그인 |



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
    "id" : STRING
    "password" : STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* id : 유저의 아이디
* password : 유저의 비밀번호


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

2. 없는 아이디
```json
{
    "status": 404,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```

3. 아이디 있음 + 비밀번호 틀림
```json
{
    "status": 403,
    "success": false,
    "message": "비밀번호가 맞지 않습니다."
}
```

4. 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 에러"
}
```