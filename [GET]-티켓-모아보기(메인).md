## [GET] 티켓 모아보기(메인)

<br>
<br>

![메인](https://user-images.githubusercontent.com/55133871/137658258-a57c89c7-77bb-4f57-92f8-b9c226aaab99.png)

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
            "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125359_343173900761.PNG?alt=media",
            "playTitleEng": "Eng",
            "playTitleKor": "키다리아저씨",
            "playDate": "2021.02.10"
        },
        {
            "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125442_913684501790.PNG?alt=media",
            "playTitleEng": "Eng",
            "playTitleKor": "키다리아저씨",
            "playDate": "2021.03.15"
        },
        {
            "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125528_182167339369.PNG?alt=media",
            "playTitleEng": "Eng",
            "playTitleKor": "해적",
            "playDate": "2021.04.12"
        },
        {
            "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125619_893909351702.PNG?alt=media",
            "playTitleEng": "Eng",
            "playTitleKor": "키다리아저씨",
            "playDate": "2021.05.11"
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