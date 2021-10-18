## [POST] 티켓 수정하기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/137658267-f831db1b-cc39-4286-9b9c-6aa93e34fda6.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  POST   | /ticket/edit | 선택한 티켓의 내용을 수정합니다. |

<br>
<br>


### Request Body

```javascript
{
   "ticket_idx": INT,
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
- ticket_idx: 티켓 인덱스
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
    "message": "티켓 수정 성공"
}
```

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