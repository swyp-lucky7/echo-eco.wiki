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
| id | Integer | 유니크키 |  |
| type | String  | (ANIMAL, PLANT)동물, 식물 | ANIMAL |
| name | String |  | 폴라 |
| description | String | 설명 | [{"step”: “설명1”}, {”step”: “설명2”}] |
| maxLevel | Integer | 맥스 레벨 | 100 |
| isPossible | Boolean | 사용가능 여부 | true 또는 false |
| pickImage | String | 이미지 url | https://~ |
| frameImage | String | 이미지 url | https://~ |

응답 예시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": [
        {
            "id": 1,
            "type": "ANIMAL",
            "name": "폴라",
            "description": "하얀 곰",
            "maxLevel": 100,
            "isPossible": true,
            "pickImage": "https://~",
            "frameImage": "https://~",
        },
        {
            "id": 2,
            "type": "ANIMAL",
            "name": "쿼카",
            "description": "쿼카",
            "maxLevel": 100,
            "isPossible": false,
            "pickImage": "https://~",
            "frameImage": "https://~",
        }
    ]
}
```

</details>