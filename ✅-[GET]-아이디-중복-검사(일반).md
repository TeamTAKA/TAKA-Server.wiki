## [GET] 아이디 중복 검사(일반)

<br>
<br>

![회원가입](https://user-images.githubusercontent.com/55133871/137658255-d60a18c6-34c4-4658-b739-6f26f0b2d8f3.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  GET  | /auth/checkId/:id | 아이디 중복 확인 |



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

### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :id | 입력한 아이디 | STRING | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "사용할 수 있는 아이디입니다.",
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
    "status": 403,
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