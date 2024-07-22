## 로그인 하이퍼링크 : 구현 완료 / 배포 완료 

**Method: Hiperlink**

URL: 각 소셜 로그인마다 하이퍼 링크 사용

<details markdown="1">
<summary>detail</summary>
    
### 요청
   
**요청 (구글  로그인):** http://13.124.73.201:8080/oauth2/authorization/google<br>
**요청 (네이버 로그인):** http://13.124.73.201:8080/oauth2/authorization/naver<br>
**요청 (카카오 로그인):** http://13.124.73.201:8080/oauth2/authorization/kakao
    
### 응답
로그인 유저정보를 백엔드 서버에 저장 후, 유저 이메일 정보를 url 에 쿼리문으로 넣어 리다이렉션


응답 예시
http://localhost:3000/loginwait?useremail=echoeco@naver.com

위 url 로 리디렉션
프론트 서버에선 해당 url 리다이렉션 시 아래 로그인 유저 토큰 api 호출 필요.

</details>

<h2> 로그인 유저 토큰 API : 구현 완료/ 배포 완료 </h2>

**Method:GET**

URL: /login/token/{userEmail}

<details markdown="1">
<summary>detail</summary>

### 요청
   
**요청 예:** http://13.124.73.201:8080/user/token/echoeco@naver.com<br>

### 응답
 
| name | type | description | example |
| --- | --- | --- | --- |
| authorization | String | 유저 JWT 토큰 | enfknajejdnakd.... |

응답 예시


```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "authorization": "enfknajejdnakd..."
    }
}
```
</details>

<h2> 로그인 유저 검증 API : 구현 완료 / 배포 완료 </h2>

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
| checkStatus | boolean | 토큰 검증 결과 | true |
| detail | String | 결과 내용 | 검증 완료. |

응답 예시

검증이 성공한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "checkStatus": true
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
        "checkStatus": false
    	"detail": 검증 실패.
    }
}
```
</details>


<h2> JWT 토큰 만료 시간 update : 구현중 / 200 응답하도록 배포 완료</h2>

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
| updateStatus | boolean | 토큰 업데이트 결과 | true |

+ 업데이트한 토큰 동일한 쿠키에 담아 전송

응답 예시

업데이트 성공한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "updateStatus": true
    }
}
```
업데이트 실패한 경우
```json
{
    "statusCode": 200,
    "responseMessage": "ok",
    "data": {
        "updateStatus": false
    }
}
```
</details>