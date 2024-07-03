<h1>아이템 API 명세서</h1>

<h2> 아이템 List API </h2>

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /item/list

<details markdown="1">
<summary>list</summary>

    
    ### 요청
    
    | name | type | description | required |
    | --- | --- | --- | --- |
    | character_id | Integer | 동물 id | O |
    
    **요청 예:** [http://13.124.73.201:8080/item/list?character_id](http://13.124.73.201:8080/item/list?Character_id)=1
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | id | Integer | 아이템의 아이디 |  |
    | name | String |  | 장난감 공 |
    | description | String | 설명 | 북극곰이 좋아하는 공 |
    | price | Integer | 구매에 필요한 포인트 | 100 |
    | level_up | Integer | 아이템이 성장시키는 레벨 | 1 |
    | image_url | String | 아이템 이미지 링크 | http://~~~/ |
    
    응답 예시
    
    ```json
    {
    	"statusCode": 200,
    	"responseMessage": "ok",
    	"data": [
    	    {
    		"id": 1,
    		"name": "장난감 공",
    		"description": "북극곰이 좋아하는 공..",
    		"price": 100,
    		"level_up": 1,
    		"image_url": "http://~~"
    	    },
    	    {
    		"id": 2,
    		"name": "이글루",
    		"description": "북극곰이 좋아하는 집..",
    		"price": 200,
    		"level_up": 2,
    		"image_url": "http://~~"
    	    }
    	]
    }
    ```
</details>
    

<h2> 아이템 클릭 API </h2>

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /item/click

<details markdown="1">
<summary>list</summary>
    
    ### 요청
    
    | name | type | description | required |
    | --- | --- | --- | --- |
    | item_id | Integer | 아이템 아이디 | O |
    
    **요청 예:** [http://13.124.73.201:8080/item/click?item_id](http://13.124.73.201:8080/item/list?Character_id)=1
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | item | Object | 클릭한 아이템의 정보 | "{<br>    “id": 1,<br>    "name": "장난감 공",<br>    "description": "북극곰이 좋아하는 공..",<br>    "price": 100,<br>    "level_up": 1,<br>    "image_url": "http://~~"<br>}|
    | user_point | Integer | 현재 유저 보유 포인트 | 1000 |
    | available_buy | boolean | 구매 가능 여부 | true |
        
    
    응답 예시
    
    ```json
    {
    	"statusCode": 200,
    	"responseMessage": "ok",
    	"data": {
    	    "item": {
    		"id": 1,
    		"name": "장난감 공",
    		"description": "북극곰이 좋아하는 공..",
    		"price": 100,
    		"level_up": 1,
    		"image_url": "http://~~"
    	    },
    	    "user_point": 1000
    	    "available_buy": true
    	}
    }
    ```
</details>

<h2> 아이템 선택 API (아이템 구매) </h2>

**Method: ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen)**

URL: /item/pick

<details markdown="1">
<summary>list</summary>
    
    ### 요청
    
    | name | type | description | required |
    | --- | --- | --- | --- |
    | item_id | Item | 아이템 아이디 | O |
    
    **요청 예:** http://13.124.73.201:8080/item/pick
    
    요청 body 
    
    ```json
    {
    	item_id: 1
    }
    ```
    
    ### 응답
    
    | name | type | description | example |
    | --- | --- | --- | --- |
    | item | Object | 클릭한 아이템의 정보 | {<br>“id": 1,<br>"name": "장난감 공",<br>"description": "북극곰이 좋아하는 공..",<br>"price": 100,<br>"level_up": 1<br>"image_url": "http://~~"<br>}|
    | user_point | Integer | 현재 유저 보유 포인트<br>(구매 후 유저 포인트) | 1000 |
    | level | Integer | 현재 캐릭터 레벨<br>(구매 후 캐릭터 레벨) | 10 |
    
    응답 예시
    
    ```json
    {
    	"statusCode": 200,
    	"responseMessage": "ok",
    	"data": {
    	    "item": {
    		"id": 1,
    		"name": "장난감 공",
    		"description": "북극곰이 좋아하는 공..",
    		"price": 100,
    		"level_up": 1,
    		"image_url": "http://~~"
    	    },
    	    "user_point": 900
    	    "level": 10
    	}
    }
    ```
</details>