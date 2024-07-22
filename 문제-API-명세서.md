## 문제 클릭 API

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /question

<details markdown="1">
<summary>details</summary>
    
### 요청

**요청 예**: [http://13.124.73.201:8080/question](http://13.124.73.201:8080/question)

<br>

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| id | Integer | 문제 id | 1 |
| name | String | 문제 이름 | 해빙 감소 |
| type | String(MULTIPLE_CHOICE, SUBJECTIVE) | 문제 타입 | MULTIPLE_CHOICE |
| head | String | 문제 헤더 | 북극의 해빙 감소가 전 세계 기후에 미치는 영향 중 옳지 않은 것은 무엇입니까? |
| body | String | 문제 바디 | {"row": "북극"}, {"row": "~"} |
| answer | String | 정답 | A |

**응답 예시**

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "id": 1,
        "name": "해빙 감소",
        "type": "MULTIPLE_CHOICE",
        "head": "북극의 해빙 감소가 전 세계 기후에 미치는 영향 중 옳지 않은 것은 무엇입니까?",
        "body": [{"row": "북극"}, {"row": "~"}],
        "answer": "A"
    }
```
</details>

<br>

## 문제 풀이 API

**Method: ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen)**

URL: /question/post

<details markdown="1">
<summary>details</summary>

### 요청

| name | type | description | example | required |
| --- | --- | --- | --- | --- |
| id | Integer | 문제 id | 1 | O |
| select | String | 선택한 답 | A | O |

**요청 예**: http://13.124.73.201:8080/question/post

요청 body

```json
{
    "id": 1,
    "select": "A"
}
```

<br>

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| answer | String | 정답(CORRECT, INCORRECT) | CORRECT |

**응답 예시**

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "answer": "CORRECT"
    }
}
```
</details>

<br>

## 영상 클릭 API

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /video

<details markdown="1">
<summary>details</summary>

### 요청

요청 예: [http://13.124.73.201:8080/video](http://13.124.73.201:8080/video)

<br>

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| id | Integer | 유니크 키 | 1 |
| name | String | 이름 | 해빙 관련 영상 |
| url | String | 링크 또는 경로 | https://.. |

**응답 예시**

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "id": 1,
        "name": "해빙 관련 영상",
        "url": "https://.."
    }
}
```

</details>

<br>

## 영상 시청 API

**Method: ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen)**

URL: /video/end

<details markdown="1">
<summary>details</summary>

### 요청

**요청 예**: [http://13.124.73.201:8080/video/end](http://13.124.73.201:8080/video/end)

<br>

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| isWatched | Boolean | 시청 여부 | true |

**응답 예시**

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "isWatched": true
    }
} 
```

</details>

<br>

## 콘텐츠 남은 횟수 API

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /contents/remaining

<details markdown="1">
<summary>details</summary>

### 요청

**요청 예**: [http://13.124.73.201:8080/contents/remaining](http://13.124.73.201:8080/contents/remaining)

<br>

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| remainQuestion | Integer (0, 1, 2, 3) | 문제 남은 횟수(하루 최대 3개) | 3 |
| remainVideo | Integer (0, 1) | 영상 시청 여부(하루 최대 1번, 시청 시 문제 3개로 리셋) | 1 |

**응답 예시**

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "remainQuestion": 3,
        "remainVideo": 1
    }
} 
```

</details>