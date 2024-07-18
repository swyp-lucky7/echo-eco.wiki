## 쓰레기 청소 완료 API

URL: /trash/clear <br>
**Method: POST**

<details markdown="1">
<summary>details</summary>


### 요청

| name | type | description | required |
| --- | --- | --- | --- |

**요청 예:** http://13.124.73.201:8080/trash/clear

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| userPoint | Integer | 유저가 가지고 있는 point | 20 |

응답 예시

#### 성공시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "addPoint": 20,
        "afterPoint": 20,
    }
}
```

#### 이미 청소를 한 유저일때
```json
{
    "statusCode": 400,
    "responseMessage": "이미 오늘 쓰레기 청소를 한 유저입니다.",
    "data": "error",
}
```

</details>

---
## 쓰레기 청소 여부 API

URL: /trash/status <br>
**Method: GET**

<details markdown="1">
<summary>details</summary>


### 요청

| name | type | description | required |
| --- | --- | --- | --- |

**요청 예:** http://13.124.73.201:8080/trash/clear

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| isClean | Boolean | 오늘의 청소 여부 ( 오늘 청소 완료시 true, 안했을 시 false ) | true |


응답 예시

#### 성공시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "isClean": true
    }
}
```

</details>