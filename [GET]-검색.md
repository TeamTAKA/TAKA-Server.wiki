## [GET] 검색

<br>
<br>

![검색](https://user-images.githubusercontent.com/55133871/137658271-5f0b52f6-65cd-4819-879e-c26ce3f3b6ee.png)

<br>
<br>

| Method |  URL   |                    기능                     |
| :----: | :-----: | :-----------------------------------------: |
|  GET  | /ticket/search/:keyword | 검색 |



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

### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :keyword | 검색어 | STRING | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "사용 가능한 아이디입니다.",
    "data" : 작업중
}
```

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