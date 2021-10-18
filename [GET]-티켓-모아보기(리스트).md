## [GET] 티켓 모아보기(리스트)

<br>
<br>

![모아보기](https://user-images.githubusercontent.com/55133871/137658262-366a4ae1-3468-4929-8abf-68514b9bbf8d.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket/list/:user_idx | 해당 유저의 전체 티켓을 리스트 형식으로 보여줍니다. |

<br>
<br>


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :user_idx | 각 유저의 idx 값 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "티켓 모아보기(리스트) 조회 성공",
    "data": 작업중
}
```
- ticket_idx : 해당 티켓의 인덱스
- ticket_name: 해당 티켓의 공연 이름 텍스트
- ticket_img: 해당 티켓의 이미지
- ticket_date: 해당 티켓의 공연 날짜 텍스트

<br>

<b>< Fail >

1. 데이터 누락

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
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