## [GET] 티켓 상세보기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/151705332-963dcac2-522e-41a7-b96c-9ec965b5feb1.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket/:ticket_idx | 선택한 티켓의 상세 정보를 보여줍니다. |

<br>
<br>


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :ticket_idx | 각 티켓의 고유번호 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "티켓 조회 성공",
    "data": {
        "userId": "1",
        "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_113503_695857325570.PNG?alt=media",
        "playTitleKor": "한글제목",
        "playTitleEng": "EngTitle",
        "playDate": "07/30",
        "playTime": "20:00",
        "playHall": "공연장이름 3관",
        "playSeat": "E열 5번",
        "playCast": "배우1, 배우2, 배우3",
        "playSeller": "인터파크",
        "playReview": "여기에는 리뷰 내용이 들어갑니다 어쩌구 저쩌구",
        "ticketId": 10
    }
}
```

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