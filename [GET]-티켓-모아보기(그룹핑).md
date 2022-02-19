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
            "playTitleKor": "해적",
            "ticketList": [
                {
                    "ticketIdx": 6,
                    "playDate": "2021.04.12",
                    "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125528_182167339369.PNG?alt=media"
                }
            ]
        },
        {
            "playTitleKor": "키다리아저씨",
            "ticketList": [
                {
                    "ticketIdx": 4,
                    "playDate": "2021.02.10",
                    "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125359_343173900761.PNG?alt=media"
                },
                {
                    "ticketIdx": 5,
                    "playDate": "2021.03.15",
                    "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125442_913684501790.PNG?alt=media"
                },
                {
                    "ticketIdx": 7,
                    "playDate": "2021.07.30",
                    "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_125528_182167339369.PNG?alt=media"
                }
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