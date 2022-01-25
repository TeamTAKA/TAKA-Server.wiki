## [POST] 티켓 추가

<br>
<br>

![추가](https://user-images.githubusercontent.com/55133871/137658260-490a2d03-916a-4bfd-8495-26b64f33a255.png)

<br>
<br>

| Method | URL             | 기능                |
| :------: | :-----------------------: | :------------------------------: | 
| POST   | /ticket/ | 새로운 티켓을 추가합니다. |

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
   "userId": INT,
   "img": STRING,
   "title_kor": STRING,
   "title_eng": STRING,
   "date": STRING,
   "time": STRING,
   "hall": STRING,
   "seat": STRING,
   "cast": STRING,
   "seller": STRING,
   "review": STRING,
}
```
- userId: 유저 아이디
- img: 티켓 이미지(컬럼 이름 상관 없음 파일로 판단해유)
- title_kor: 공연 이름(한글)
- title_eng: 공연 이름(영어)
- date: 공연 날짜 정보
- time: 공연 시간 정보(근데 날짜랑 합치는 게 더 나을 것 같기도 하고..)
- hall: 공연장 정보
- seat: 좌석 정보
- cast: 캐스트 정보
- seller: 예매처
- review: 후기


<br>
<br>

### Response

<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "data": {
        "cardId": 1,
        "userId": "1",
        "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220126_014326_153044921685.png?alt=media",
        "playTitleKor": "한글 제목",
        "playTitleEng": "Eng Title",
        "playDate": "07/30",
        "playTime": "20:00",
        "playHall": "어쩌구공연장 3관",
        "playSeat": "E열 5번",
        "playCast": "배우1, 배우2, 배우3",
        "playSeller": "예스24",
        "playReview": "리뷰를 어쩌구 저쩌구 남기겠지요? 어쩌구 저쩌구 우아아악"
    }
}
```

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