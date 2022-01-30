## [PUT] 티켓 수정하기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/137658267-f831db1b-cc39-4286-9b9c-6aa93e34fda6.png)

<br>
<br>

| Method |     URL      |                    기능                    |
| :----: | :-----------: | :-----------------------------------------: |
|  PUT  | /ticket/:ticketId | 선택한 티켓의 내용을 수정합니다. |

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
   "ticket_id": INT,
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
- ticket_id: 티켓 고유 번호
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
    "message" : "티켓 수정 성공"
    "data": 1
}
```
* data : 수정된 ticket의 id 번호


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