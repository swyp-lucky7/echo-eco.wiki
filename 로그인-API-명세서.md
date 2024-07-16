## 로그인 API => 구현 완료 / 배포 완료 

**Method: Hiperlink**

URL: 각 소셜 로그인마다 하이퍼 링크 사용

<details markdown="1">
<summary>detail</summary>
    
### 요청
   
**요청 (구글  로그인):** http://13.124.73.201:8080/oauth2/authorization/google<br>
**요청 (네이버 로그인):** http://13.124.73.201:8080/oauth2/authorization/naver<br>
**요청 (카카오 로그인):** http://13.124.73.201:8080/oauth2/authorization/kakao
    
### 응답
로그인 처리 후 JWT 토큰을 생성해 쿠키에 넣어 반환<br>
쿠키 이름: Authorization<br>
이후 api 호출시 쿠키를 함께 백엔드 서버로 보내면, 백엔드 서버에서 검증 진행.


응답 예시
<img width="1283" alt="image" src="https://github.com/swyp-lucky7/echo-eco/assets/83411161/3556068c-4734-4c55-b751-d32e7963f4c5">

</details>

<h2> 로그인 유저 검증 API => 구현 완료 / 배포 완료 </h2>

**Method:GET**

URL: /user/check

<details markdown="1">
<summary>detail</summary>

### 요청
   
**요청 예:** http://13.124.73.201:8080/user/check<br>
 '+ Authorization 쿠키 와 함께 요청

### 응답
 
| name | type | description | example |
| --- | --- | --- | --- |
| check_status | boolean | 토큰 검증 결과 | true |
| detail | String | 결과 내용 | 검증 완료. |

응답 예시

검증이 성공한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "check_status": true
    	"detail": 검증 완료.
    }
}
```
검증이 실패한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "check_status": false
    	"detail": 검증 실패.
    }
}
```
</details>


<h2> JWT 토큰 만료 시간 update => 구현중 / 200 응답하도록 배포 완료</h2>

**Method:GET**

URL: /user/token/update

<details markdown="1">
<summary>detail</summary>

### 요청
   
**요청 예:** http://13.124.73.201:8080/user/token/update<br>
 '+ Authorization 쿠키 와 함께 요청

### 응답
 
| name | type | description | example |
| --- | --- | --- | --- |
| update_status | boolean | 토큰 업데이트 결과 | true |

+ 업데이트한 토큰 동일한 쿠키에 담아 전송

응답 예시

업데이트 성공한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "update_status": true
    }
}
```
업데이트 실패한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "update_status": false
    }
}
```
</details>