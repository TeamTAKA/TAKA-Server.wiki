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
    "message": "일반 회원가입 성공",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMyLCJpZCI6ImdkZHFhYWdnZyIsImlhdCI6MTY4ODc1NzYyNiwiZXhwIjoxNjg4NzYxMjI2LCJpc3MiOiJjeWgifQ.qqJdEwlgFVSVlWmbX7poDu9MYv1e2MRrVovuk2Dae7I",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjMyLCJpZCI6ImdkZHFhYWdnZyIsImlhdCI6MTY4ODc1NzYyNiwiZXhwIjoxNjg5MzYyNDI2LCJpc3MiOiJjeWgifQ.FuPhmoRKZpRN66joHoA0uwpjwRXPk6O2PGR681_EkZE"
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