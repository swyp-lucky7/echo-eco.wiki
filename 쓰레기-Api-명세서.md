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
| character | Object | 사용중인 동물의 정보 | json |
| level | Integer | 현재 캐릭터 레벨 | 29 |
| environment | String | clean, trash | clean |
| backgroundImage | String | url | https://~ |
| characterImage | String | url | https://~ |

응답 예시

#### 성공시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "character": {
            "id": 1,
            "type": "ANIMAL",
            "name": "폴라",
            "description": "하얀 곰",
            "maxLevel": 100,
            "isPossible": true
        },
        "level": 25,
        "environment": "clean",
        "backgroundImage": "https://~",
        "characterImage": "https://~",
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