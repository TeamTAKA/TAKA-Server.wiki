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

}
```



<br>
<br>


### Response

<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "티켓 수정 성공"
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