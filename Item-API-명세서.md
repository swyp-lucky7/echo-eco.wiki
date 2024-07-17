<h2> 아이템 List API </h2>

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /item/list

<details markdown="1">
<summary>list</summary>

    
### 요청
   
**요청 예:** [http://13.124.73.201:8080/item/list](http://13.124.73.201:8080/item/list)
    
### 응답
 
| name | type | description | example |
| --- | --- | --- | --- |
| id | Long | 아이템의 아이디 |  |
| name | String |  | 장난감 공 |
| description | String | 설명 | 북극곰이 좋아하는 공 |
| price | Integer | 구매에 필요한 포인트 | 100 |
| levelUp | Integer | 아이템이 성장시키는 레벨 | 1 |
| imageUrl | String | 아이템 이미지 링크 | http://~~~/ |
    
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
    	    "levelUp": 1,
            "imageUrl": "http://~~"
    	},
    	{
    	    "id": 2,
    	    "name": "이글루",
    	    "description": "북극곰이 좋아하는 집..",
    	    "price": 200,
    	    "levelUp": 2,
    	    "imageUrl": "http://~~"
    	}
    ]
}
```
</details>
    

<h2> 아이템 클릭 API </h2>

**Method: ![](https://img.shields.io/static/v1?label=&message=GET&color=blue)**

URL: /item/detail

<details markdown="1">
<summary>list</summary>
    
### 요청
    
| name | type | description | required |
| --- | --- | --- | --- |
| itemId | Long | 아이템 아이디 | O |
 
**요청 예:** http://13.124.73.201:8080/item/detail

요청 body
```json
{
    	"itemId": 1
}
```
    
### 응답
    
| name | type | description | example |
| --- | --- | --- | --- |
| item | Object | 클릭한 아이템의 정보 | "{<br>    “id": 1,<br>    "name": "장난감 공",<br>    "description": "북극곰이 좋아하는 공..",<br>    "price": 100,<br>    "levelUp": 1,<br>    "imageUrl": "http://~~"<br>}|
| userPoint | Integer | 현재 유저 보유 포인트 | 1000 |
| availableBuy | boolean | 구매 가능 여부 | true |
        
    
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
    	    "levelUp": 1,
    	    "imageUrl": "http://~~"
    	},
    	"userPoint": 1000
    	"availableBuy": true
    }
}
```
</details>

<h2> 아이템 선택 API (아이템 구매) </h2>

**Method: ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen)**

URL: /item/buy

<details markdown="1">
<summary>list</summary>
    
### 요청
    
| name | type | description | required |
| --- | --- | --- | --- |
| itemId | Long | 아이템 아이디 | O |
    
**요청 예:** http://13.124.73.201:8080/item/buy
    
요청 body 
    
```json
{
    	"itemId": 1
}
```
    
### 응답
    
| name | type | description | example |
| --- | --- | --- | --- |
| item | Object | 클릭한 아이템의 정보 | {<br>“id": 1,<br>"name": "장난감 공",<br>"description": "북극곰이 좋아하는 공..",<br>"price": 100,<br>"levelUp": 1<br>"imageUrl": "http://~~"<br>}|
| userPoint | Integer | 현재 유저 보유 포인트<br>(구매 후 유저 포인트) | 1000 |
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
    	    "levelUp": 1,
    	    "imageUrl": "http://~~"
    	},
    	"userPoint": 900
    	"level": 10
    }
}
```
</details>