## [GET] 티켓 모아보기(메인)

<br>
<br>

![메인](https://user-images.githubusercontent.com/55133871/137658258-a57c89c7-77bb-4f57-92f8-b9c226aaab99.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket/main/:user_idx | 해당 유저의 전체 티켓을 리스트 형식으로 보여줍니다. |

<br>
<br>


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :user_idx | 각 유저의 고유번호 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "전체 티켓 조회 성공",
    "data": [
        {
            "ticketIdx": 1,
            "userIdx": 1,
            "playTitleKor": "제목1",
            "playTitleEng": "EngTitle1",
            "playDate": "07/30",
            "playTime": "20:00",
            "playHall": "공연장1",
            "playSeat": "좌석1",
            "playCast": "캐스트1, 캐스트2, 캐스트3",
            "playSeller": "판매처1",
            "playReview": "리뷰 리뷰 리뷰 111",
            "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_122204_999034842824.PNG?alt=media",
            "isDeleted": false,
            "updatedAt": "2022-02-09T15:00:00.000Z"
        },
        {
            "ticketIdx": 3,
            "userIdx": 1,
            "playTitleKor": "제목2",
            "playTitleEng": "EngTitle2",
            "playDate": "07/30",
            "playTime": "20:00",
            "playHall": "공연장2",
            "playSeat": "좌석2",
            "playCast": "캐스트4, 캐스트5, 캐스트6",
            "playSeller": "판매처2",
            "playReview": "리뷰 리뷰 리뷰 222",
            "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_122204_999034842824.PNG?alt=media",
            "isDeleted": false,
            "updatedAt": "2022-02-09T15:00:00.000Z"
        }
    ]
}
```
* ticketIdx 순으로 출력되어서 오래된 티켓부터 갈 것 같은데 혹시 역순으로 정렬 필요하면 말씀해주세요!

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