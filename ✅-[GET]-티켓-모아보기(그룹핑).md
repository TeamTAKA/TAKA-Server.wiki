## [GET] 티켓 모아보기(그룹핑)

<br>
<br>

![모아보기](https://user-images.githubusercontent.com/55133871/137658262-366a4ae1-3468-4929-8abf-68514b9bbf8d.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket/group | 해당 유저의 전체 티켓을 리스트 형식으로 보여줍니다. |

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
    "message": "제목별 전체 티켓 조회 성공",
    "data": [
        {
            "titleKor": "바꿨다고 해볼게",
            "ticketList": [
                {
                    "ticketIdx": 2,
                    "date": "2021.10.11",
                    "coverImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688743733411.PNG"
                }
            ]
        },
        {
            "titleKor": "예를 들어",
            "ticketList": [
                {
                    "ticketIdx": 4,
                    "date": "2022.09.10",
                    "coverImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688738908333.PNG"
                },
                {
                    "ticketIdx": 6,
                    "date": "2022.09.11",
                    "coverImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688742658781.PNG"
                }
            ]
        },
        {
            "titleKor": "테스트용",
            "ticketList": [
                {
                    "ticketIdx": 8,
                    "date": "2022.10.11",
                    "coverImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688745845903.PNG"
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