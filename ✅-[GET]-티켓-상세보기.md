## [GET] 티켓 상세보기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/151705332-963dcac2-522e-41a7-b96c-9ec965b5feb1.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /ticket/detail/:ticket_idx | 선택한 티켓의 상세 정보를 보여줍니다. |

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
        "ticketIdx": 10,
        "titleKor": "키다리아저씨",
        "titleEng": "Eng",
        "date": "2021.03.15",
        "time": "20:00",
        "hall": "백암아트홀",
        "seat": "F열",
        "cast": "유리아, 송원",
        "seller": "예스24",
        "review": "리뷰를 한번 적어봅시다..",
        "coverImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688736751862.PNG",
        "count": 2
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