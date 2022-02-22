## [POST] 회원가입(일반)

<br>
<br>

![회원가입](https://user-images.githubusercontent.com/55133871/137658255-d60a18c6-34c4-4658-b739-6f26f0b2d8f3.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /auth/signup | 회원가입 |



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
    "message": "회원 가입 성공",
    "data": {
        "userIdx": 1,
        "accesstoken": "eyJhbGcCJ9.eyJpZCI6Im5ld1Rlc3RlciIsIasdjkflwpaskdflmZjU5ODg1YTUzNzY5NGMyZjQ2NDg5MDE5M2RhMWMxNGE2OTIxNzk0NzI3NjYzZDk0MTIiLCJ1c2VySWR4IjoxNiwiaWF0IjoxNjQ1NTMwNTEyLCJleHAiOjE2NDgasdfjkasfPUy4_-OWv_GiBJY3pIDv662mD3tP5NfGMls4c"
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

2. 아이디 중복
```json
{
    "status": 202,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```

3. 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 에러"
}
```