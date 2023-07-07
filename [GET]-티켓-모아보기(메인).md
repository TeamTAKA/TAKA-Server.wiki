## [GET] 티켓 모아보기(메인)

<br>
<br>

![메인](https://user-images.githubusercontent.com/55133871/137658258-a57c89c7-77bb-4f57-92f8-b9c226aaab99.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket | 해당 유저의 전체 티켓을 리스트 형식으로 보여줍니다. |

<br>
<br>


### Request Header

```
{
    "accesstoken" : 로그인했을 때 받은 토큰 보내주시면 됩니다.
}
```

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
            "ticketIdx": 2,
            "ticketImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688736116893.PNG",
            "ticketTitleEng": "title in English",
            "ticketTitleKor": "제목입니당",
            "ticketDate": "2022.01.23"
        },
        {
            "ticketIdx": 3,
            "ticketImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688736751862.PNG",
            "ticketTitleEng": "title in English",
            "ticketTitleKor": "예를 들어",
            "ticketDate": "2022.04.05"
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