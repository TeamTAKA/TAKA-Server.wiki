## [POST] 회원가입

<br>
<br>

![회원가입](https://user-images.githubusercontent.com/55133871/137658255-d60a18c6-34c4-4658-b739-6f26f0b2d8f3.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /user/signup | 회원가입 |



<br>
<br>



### Request Header

```
{
 "Content-Type": "multipart/form-data; boundary=<calculated when request is sent>"
}
```


<br>
<br>




### Request Body

```javascript
{
  "user_id": STRING,
  "user_password": STRING,
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* user_id : 유저의 아이디
* user_password : 유저의 비밀번호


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
    "data": 1
}
```
- data : user_idx

**ㅤ**

<br>

<b> < Fail >

1. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

2. 이메일 중복
```javascript
{
    "status": 403,
    "success": false,
    "message": "이미 사용중인 아이디입니다."
}
```

3. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```