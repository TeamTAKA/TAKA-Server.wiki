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

### Request Header

```
{
    "Content-Type": "application/json"
    "accesstoken" : 로그인했을 때 받은 토큰 보내주시면 됩니다.
}
```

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
        "playTitleKor": "키다리아저씨",
        "playTitleEng": "Eng",
        "playDate": "2021.03.15",
        "playTime": "20:00",
        "playHall": "백암아트홀",
        "playSeat": "F열",
        "playCast": "유리아, 송원",
        "playSeller": "예스24",
        "playReview": "리뷰를 한번 적어봅시다..",
        "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125442_913684501790.PNG?alt=media",
        "playCount": 3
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