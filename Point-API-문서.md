## 현재 유저 포인트 API : 구현중 (API 명세서 details 수정 필요)

URL: /user/point <br>
**Method: Get**

<details markdown="1">
<summary>details</summary>


### 요청

| name | type | description | required |
| --- | --- | --- | --- |
| type | String (ANIMAL, PLANT) | 동물: ANIMAL, 식물: PLANT, 모두 검색일 경우 적지 않는다. | X |
| isPossible | String (true, false) | 캐릭터 사용 가능 여부 | X |

**요청 예:** http://13.124.73.201:8080/character/list?type=ANIMAL&isPossible=true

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

---

## 유저 포인트 증가 API : 구현중 (API 명세서 details 수정 필요)

URL: /user/point <br>
**Method: Post**

<details markdown="1">
<summary>details</summary>


### 요청

| name | type | description | required |
| --- | --- | --- | --- |
| type | String (ANIMAL, PLANT) | 동물: ANIMAL, 식물: PLANT, 모두 검색일 경우 적지 않는다. | X |
| isPossible | String (true, false) | 캐릭터 사용 가능 여부 | X |

**요청 예:** http://13.124.73.201:8080/character/list?type=ANIMAL&isPossible=true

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

---