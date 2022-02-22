## [DELETE] 티켓 삭제하기

<br>
<br>

![상세보기](https://user-images.githubusercontent.com/55133871/137658267-f831db1b-cc39-4286-9b9c-6aa93e34fda6.png)

<br>
<br>


| Method | URL                    | 기능                          |
| ------ | ----------------------- | ----------------------------- |
| DELETE | /ticket/:ticket_idx | 선택한 티켓을 삭제합니다. |

<br>
<br>

### Request Header

```
{
    "Content-Type": "application/json"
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


### Response



<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "티켓 삭제 성공"
}
```

<br> ㅤ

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
