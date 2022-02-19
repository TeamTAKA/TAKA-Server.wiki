## [POST] 검색

<br>
<br>

![검색](https://user-images.githubusercontent.com/55133871/137658271-5f0b52f6-65cd-4819-879e-c26ce3f3b6ee.png)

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
 "Content-Type": "application/json"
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

* url에 한글 들어가는 건 영 아닌 것 같아 POST로 만들었습니다.
* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* keyword : 검색 키워드

<br>
<br>

### Response

<br>

<b>< Success >

1. 결과 있음
```javascript
{
    "status": 200,
    "success": true,
    "message": "티켓 검색 성공",
    "data": [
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
* 결과가 없을 경우 빈 배열을 보내줍니다.

**ㅤ**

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