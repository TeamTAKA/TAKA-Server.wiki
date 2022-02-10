## [GET] 티켓 모아보기(그룹핑)

<br>
<br>

![모아보기](https://user-images.githubusercontent.com/55133871/137658262-366a4ae1-3468-4929-8abf-68514b9bbf8d.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket/listGroup/:userIdx | 해당 유저의 전체 티켓을 리스트 형식으로 보여줍니다. |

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
            "playTitleKor": "키다리아저씨",
            "playTitleEng": "Eng"
            "ticletList" : [
              {
                "ticketIdx": 4,
                "playDate": "02/10",
                "playTime": "20:00",
                "playHall": "백암아트홀",
                "playSeat": "C열",
                "playCast": "유리아, 최고",
                "playSeller": "예스24",
                "playReview": "리뷰 하나",
                "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125359_343173900761.PNG?alt=media",
              },
              {
                "ticketIdx": 5,
                "playDate": "02/18",
                "playTime": "14:30",
                "playHall": "백암아트",
                "playSeat": "좌석",
                "playCast": "배우, 배우",
                "playSeller": "예스24",
                "playReview": "리뷰 둘",
                "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125359_343173900761.PNG?alt=media",
              }
            ]
        },
        {
            "playTitleKor": "해적",
            "playTitleEng": "Eng",
            "ticletList" : [
              {
                "ticketIdx": 6,
                "playDate": "03/11",
                "playTime": "20:00",
                "playHall": "드림아트센터",
                "playSeat": "C열",
                "playCast": "임찬민, 랑연",
                "playSeller": "예스24",
                "playReview": "리뷰 셋",
                "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125359_343173900761.PNG?alt=media",
              },
            ]
        }
    ]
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