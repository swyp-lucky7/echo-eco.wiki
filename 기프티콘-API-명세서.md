## 기프티콘 이메일 전송 API

URL: /gifticon <br>
**Method: POST**

<details markdown="1">
<summary>details</summary>


### 요청

| name | type | description | required |
| --- | --- | --- | --- |
| email | String | 기프티콘 받을 이메일 | O |

**요청 예:** http://13.124.73.201:8080/gifticon
```json
{
    "email": "aaa@aaa.com"
}
```

### 응답

| name | type | description | example |
| --- | --- | --- | --- |

응답 예시

#### 성공시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": "ok",
}
```

</details>

---

## 기프티콘 받았는지 여부 api

URL: /gifticon/check <br>
**Method: GET**

<details markdown="1">
<summary>details</summary>


### 요청
X

**요청 예:** http://13.124.73.201:8080/gifticon/check

### 응답

| name | type | description | example |
| --- | --- | --- | --- |
| isPost | Boolean | 이미 보냈는지 체크 | true |

응답 예시

#### 성공시

```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "isPost": true,
    }
}
```

</details>
