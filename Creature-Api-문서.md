# 일반 API 명세
 
![](https://img.shields.io/static/v1?label=&message=GET&color=blue)
![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen)
![](https://img.shields.io/static/v1?label=&message=PUT&color=orange)
![](https://img.shields.io/static/v1?label=&message=DELETE&color=red)
![](https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen)
![](https://img.shields.io/static/v1?label=&message=ON&color=blue) 
 
### API Description
![](https://img.shields.io/static/v1?label=&message=GET&color=blue)
 **동물 List API**
 
<details markdown="1">
<summary>Detail</summary>

 
#### 요청
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| type | String (ANIMAL, PLANT) | 동물일 경우 **ANIMAL**, 식물일 경우 **PLANT**, 모두 검색일 경우 적지 않습니다 | X |
| isPossible | String (true, false) | 이 동물이 사용가능한지 여부 | X |


#### 응답
| name | type | description |
| :---: | :---: | :---: |
| id | int | 유니크키 | 
| 
 
 
  <details markdown="1">
  <summary>example</summary>
 
  ```
    // example
  ```
  </details>
 
</details>
<br>
 
 
 
 
 
 
### 예제: 속해있는 모든 채팅방 소켓 room들에 접속 요청
 
> ![](https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen)  
> client:joinAllChatrooms
 
<details markdown="1">
<summary>detail</summary>
 
해당 사용자가 속해있는 모든 room에 접속 요청을 보냄.
 
#### Message Object
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| chatroomIds | integer | 사용자가 속해있는 room id 리스트 | Required |
 
 
  <details markdown="1">
  <summary>example</summary>
 
  ```
    socket.emit("client:joinAllChatrooms", [1, 2]);
  ```
  </details>
<br>