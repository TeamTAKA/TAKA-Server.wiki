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
        "userIdx": 16,
        "accesstoken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Im5ld1Rlc3RlciIsImhhc2hlZCI6IjZhYjdmNGQwZWY1YTlmZjU5ODg1YTUzNzY5NGMyZjQ2NDg5MDE5M2RhMWMxNGE2OTIxNzk0NzI3NjYzZDk0MTIiLCJ1c2VySWR4IjoxNiwiaWF0IjoxNjQ1NTMwNTEyLCJleHAiOjE2NDgxMjI1MTIsImlzcyI6InRha2EifQ.1xgNdfPUy4_-OWv_GiBJY3pIDv662mD3tP5NfGMls4c"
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