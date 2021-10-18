## [POST] 티켓 추가

<br>
<br>

![추가](https://user-images.githubusercontent.com/55133871/137658260-490a2d03-916a-4bfd-8495-26b64f33a255.png)

<br>
<br>

| Method | URL             | 기능                |
| :------: | :-----------------------: | :------------------------------: | 
| POST   | /ticket | 새로운 티켓을 추가합니다. |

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

```
{
   "user_idx": INT,
   "ticket_img": STRING,
   "ticket_name": STRING,
   "ticket_date": STRING,
   "ticket_round": INT, //회차가 몇번 봤는지를 의미하는게 맞는지 확인 필요
   "ticket_hall": STRING,
   "ticket_seat": STRING,
   "ticket_cast": STRING,
}
```
- user_idx: 유저 인덱스


<br>
<br>

## Response



<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "티켓 추가 성공",
    "data": 11
}
```
* data : 추가된 ticket_idx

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

```
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```