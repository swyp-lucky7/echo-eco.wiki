## 문제 List API

**Method: GET**
URL: /question/list

<details markdown="1">
<summary>details</summary>
    
    ### 요청
    
    | name | type | description | required |
    | --- | --- | --- | --- |
    | question_id | Integer | 문제 id | X |
    
    **요청 예**: [http://13.124.73.201:8080/question/list?question_id=1](http://13.124.73.201:8080/question/list?question_id=1&isSolved=false)
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | id | Integer | 유니크 키 |  |
    | name | String | 이름 | 해빙 감소 |
    | type | String | 타입(MULTIPLE_CHOICE, SUBJECTIVE) | MULTIPLE_CHOICE |
    | head | String | 내용 | 북극의 해빙 감소가 어쩌구 |
    | body | String | 선지 | [{"row": "북극"}, {"row": "~"}] |
    | answer | String | 정답 | A |
    
    **응답 예시**
    
    ```json
    {
    		"statusCode": 200,
    		"responseMessage": "ok",
    		"data": [
    				{
    						"id": 1,
    						"name": "해빙 감소",
    						"type": "MULTIPLE_CHOICE",
    						"head": "북극의 해빙 감소가 전 세계 기후에 미치는 영향 중 옳지 않은 것은 무엇입니까?",
    						"body": [{"row": "북극"}, {"row": "~"}],
    						"answer": "A"
    				},
    				{
    						"id": 2,
    						"name": "해수면 상승",
    						"type": "MULTIPLE_CHOICE",
    						"head": "가뭄은 기상이변의 한 예시로 볼 수 있을까요?",
    						"body": [{"row": "북극"}, {"row": "~"}],
    						"answer": "B"
    				}
    		]
    }
    ```
</details>
    
---

## 문제 제공 API

**Method: GET**
URL: /question/given

<details markdown="1">
<summary>details</summary>
    
    ### 요청
    
    | name | type | description | required |
    | --- | --- | --- | --- |
    | question_id | String | 문제 id | O |
    
    **요청 예**: [http://13.124.73.201:8080/question/given?question_id=1](http://13.124.73.201:8080/question/given?question_id=1&isSolved=false)
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | question | Object | 제공된 문제의 정보 | {
        "id": 1,
        "name": "해빙 감소",
        "type": "MULTIPLE_CHOICE",
        "head": "북극의 해빙 감소가 ...",
        "body": [{"row": "북극"}, {"row": "~"}],
        "answer": "A"
    } |
    
    **응답 예시**
    
    ```json
    {
    		"statusCode": 200,
    		"responseMessage": "ok",
    		"data": {
    				"question": {
    						"id": 1,
    						"name": "해빙 감소",
    						"type": "MULTIPLE_CHOICE",
    						"head": "북극의 해빙 감소가 전 세계 기후에 미치는 영향 중 옳지 않은 것은 무엇입니까?",
    						"body": [{"row": "북극"}, {"row": "~"}],
    						"answer": "A"
    				}
    		}
    }
    ```
</details>

---

## 문제 풀이 API

**Method: POST**
URL: /question/solving

<details markdown="1">
<summary>details</summary>
    
    ### 요청
    
    | name | type | description | example | required |
    | --- | --- | --- | --- | --- |
    | id | Integer | 문제 id | 1 | O |
    | select | String | 선택한 답 | A | O |
    
    **요청 예**: http://13.124.73.201:8080/question/solving
    
    요청 body
    
    ```json
    {
    		"id": 1
    		"select": "A"
    }
    ```
    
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

---

## 문제 카운트 API

**Method: GET**
URL: /question/count

<details markdown="1">
<summary>details</summary>
    
    ### 요청
    
    요청 파라미터 X
    
    **요청 예**: [http://13.124.73.201:8080/question/count](http://13.124.73.201:8080/question/count)
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | count | Integer | 문제 푼 횟수 | 2 |
    
    **응답 예시**
    
    ```json
    {
    		"statusCode": 200,
        "responseMessage": "ok",
        "data": {
    		    "count": 2
    		}
    } 
    ```
</details>

---

## 영상 클릭 API

**Method: GET**
URL: /video/click

<details markdown="1">
<summary>details</summary>
    
    ### 요청
    
    | name | type | description | required |
    | --- | --- | --- | --- |
    | video_id | String | 영상 id | O |
    
    요청 예: [http://13.124.73.201:8080/video/click?video_id=1](http://13.124.73.201:8080/video/click?video_id=1)
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | name | String | 이름 | 해빙 관련 영상 |
    | url | String | 링크 또는 경로 | https://.. |
    | isWatched | Boolean | 시청 여부 | false |
    
    **응답 예시**
    
    ```json
    {
    		"statusCode": 200,
    		"responseMessage": "ok",
    		"data": {
    				"name": "해빙 관련 영상",
    				"url": "https://..",
    				"isWatched": "false"
    		}
    }
    ```

</details>

---
    

## 콘텐츠 남은 횟수 API

**Method: GET**
URL: /question/remaining

<details markdown="1">
<summary>details</summary>
    
    ### 요청
    
    요청 파라미터 X
    
    **요청 예**: [http://13.124.73.201:8080/question/list?question/remaining](http://13.124.73.201:8080/question/list?question/remaining)
    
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