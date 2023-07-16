## [POST] 검색

<br>
<br>

![serach](https://github.com/TeamTAKA/TAKA-Server/assets/55133871/74b1a75a-f1b3-4d64-8dab-aa211e123d6b)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | /ticket/search | 검색 |



<br>
<br>



### Request Header

```
{
    "Content-Type": "multipart/form-data"
    "accesstoken" : 로그인했을 때 받은 토큰 보내주시면 됩니다.
}
```



<br>
<br>

### Request Body

```javascript
{
    "keyword" : STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* keyword : 검색 키워드

<br>
<br>

### Response

<br>

<b>< Success >
```javascript
{
    "status": 200,
    "success": true,
    "message": "티켓 검색 성공",
    "data": [
        {
            "titleKor": "시카고",
            "ticketList": [
                {
                    "ticketIdx": 2,
                    "date": "2021.10.11",
                    "coverImage": "https://taka-image.s3.ap-northeast-2.amazonaws.com/1688743733411.PNG"
                }
            ]
        },
        {
            "titleKor": "시카고의 유령",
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
        }
    ]
}
```
* 결과가 없을 경우 빈 배열을 보내줍니다.

<br>

<b> < Fail >

1. 데이터 누락

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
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