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

```javascript
{
   "user_idx": INT,
   "ticket_img": STRING,
   "ticket_name": STRING,
   "ticket_date": STRING,
   "ticket_time": STRING,
   "ticket_hall": STRING,
   "ticket_seat": STRING,
   "ticket_cast": STRING,
   "ticket_memo": STRING
}
```
- user_idx: 유저 인덱스
- ticket_img: 티켓 이미지
- ticket_name: 공연 이름
- ticket_date: 공연 날짜
- ticket_time: 회차 정보
- ticket_hall: 공연장 정보
- ticket_seat: 좌석 정보
- ticket_cast: 캐스트 정보
- ticket_memo: 메모


<br>
<br>

### Response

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

```json
{
    "status": 500,
    "success": false,
    "message": "서버 에러"
}
```