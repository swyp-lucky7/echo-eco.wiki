## 현재 유저 포인트 API : 구현중

URL: /user/point <br>
**Method: Get**

<details markdown="1">
<summary>details</summary>


### 요청

요청 파라미터 X
JWT 토큰 사용

**요청 예:** http://13.124.73.201:8080/user/point

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| userPoint | Integer | 유저 보유 포인트 |  |


응답 예시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data" : {
            "userPoint": 100,
           }
    
}
```

</details>

---

## 유저 포인트 증가 API : 삭제 (다른 api 를 통해 포인트 증가할 예정)

URL: /user/point <br>
**Method: Post**

<details markdown="1">
<summary>details</summary>


### 요청

JWT 토큰 사용

| name | type | description | required |
| --- | --- | --- | --- |
| userPoint | int | 증가시킬 포인트 | O |

**요청 예:** http://13.124.73.201:8080/user/point

요청 body
```json
{
    "userPoint": 1
}
```

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| userPoint | Integer | 유저 보유 포인트 (증가된 후) |  |


응답 예시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data" : {
            "userPoint": 100,
           }
    
}
```

</details>

---