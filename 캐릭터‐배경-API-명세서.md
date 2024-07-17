## 캐릭터 List API

URL: /character/list <br>
**Method: GET**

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

## 캐릭터 선택 API

URL: /character/pick <br>
**Method: POST**

<details markdown="1">
<summary>details</summary>

### 요청

| name | type | description | required |
| --- | --- | --- | --- |
| characterId | Integer | 동물 id | O |

**요청 예시:** http://13.124.73.201:8080/character/pick

요청 body 

```json
{
    "character_id": 1
}
```

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| id | Integer | 유니크키 |  |
| type | String | (ANIMAL, PLANT)동물, 식물 | ANIMAL |
| name | String |  | 폴라 |
| description | String | 설명 | [{"step”: “설명1”}, {”step”: “설명2”}] |
| maxLevel | Integer | 맥스 레벨 | 100 |
| isPossible | Boolean | 사용가능 여부 | true 또는 false |

응답 예시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "id": 1,
        "type": "ANIMAL",
        "name": "폴라",
        "description": "하얀 곰",
        "maxLevel": 100,
        "isPossible": true
    },
}
```
</details>    

---

## 유저 정보 API : 구현, 배포 완료 / 테스트 진행중 (유저 보유 포인트, 영상 및 퀴즈 남은 횟수 리턴 추가?)

URL: /character/user <br>
**Method: GET**

<details markdown="1">
<summary>details</summary>

 ### 요청
    
요청 파라미터 X ( 세션 이용 )

**요청 예:** http://13.124.73.201:8080/character/user

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| character | Object | 사용중인 동물의 정보 | json |
| level | Integer | 현재 캐릭터 레벨 | 29 |
| environment | String | clean, trash | clean |
| backgroundImage | String | url | https://~ |
| characterImage | String | url | https://~ |
| userPoint | Integer | 유저가 가지고 있는 Point | 1000 |



응답 예시

유저가 키우고 있는 캐릭터가 있을 경우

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
        "userPoint": 1000,
    }
}
```

유저가 키우고 있는 캐릭터가 없을 경우

```json
{
    "statusCode": 400,
    "responseMessage": "Bad Request",
    "data": "사용하고 있는 캐릭터가 없습니다"
}
```
</details> 

---


## 캐릭터 삭제 API : 구현중 (API 명세서 details 수정 필요)

URL: /character/delete <br>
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

## 캐릭터 성장 완료 메시지 API : 구현중 (API 명세서 details 수정 필요)

URL: /character/maxlevel <br>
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