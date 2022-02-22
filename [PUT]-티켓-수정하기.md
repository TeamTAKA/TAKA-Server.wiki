## [PUT] 티켓 수정하기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/137658267-f831db1b-cc39-4286-9b9c-6aa93e34fda6.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  PUT  | /ticket/:ticketIdx | 선택한 티켓의 내용을 수정합니다. |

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

### Request Query

| key       | 설명        | 타입 | 비고     |
| --------- | ----------- | ---- | -------- |
| :ticket_idx | 티켓 인덱스 | INT  | NOT NULL |


<br>
<br>


### Request Body

```javascript
{
   "img": STRING,
   "titleKor": STRING,
   "titleEng": STRING,
   "date": STRING,
   "time": STRING,
   "hall": STRING,
   "seat": STRING,
   "cast": STRING,
   "seller": STRING,
   "review": STRING,
}
```
- img: 티켓 이미지(컬럼 이름 상관 없음 파일로 판단해유)
- titleKor: 공연 이름(한글)
- titleEng: 공연 이름(영어)
- date: 공연 날짜 정보
- time: 공연 시간 정보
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
    "message": "티켓 수정 성공",
    "data": {
        "playTitleKor": "바꾼 제목",
        "playTitleEng": "Orphans",
        "playDate": "2021.07.30",
        "playTime": "20:00",
        "playHall": "바뀐",
        "playSeat": "정보로",
        "playCast": "넘어옵니다",
        "playSeller": "랄랄루",
        "playReview": "수정한 리뷰 정보",
        "playImage": "https://firebasestorage.googleapis.com/v0/b/taka-1dd38.appspot.com/o/20220210_122204_999034842824.PNG?alt=media",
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