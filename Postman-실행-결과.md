
# CREATE(POST)

![create](https://user-images.githubusercontent.com/43194732/85053424-6e9aa380-b1d5-11ea-9a89-09fc1acbe809.PNG)

* 새로운 product를 생성하여 id = 11인 product 생성
* HttpStatus.CREATED 가 return 된 것을 확인(201)

<br><br>
<hr>

# GET

### GET ALL
![getAll](https://user-images.githubusercontent.com/43194732/85053687-dbae3900-b1d5-11ea-87f6-6dafa0d32755.PNG)
* 10개의 product가 전부 조회된 것을 확인
<br>

### GET ID
![getId](https://user-images.githubusercontent.com/43194732/85053716-e799fb00-b1d5-11ea-9480-14af96b4ba5b.PNG)
* id=2 인 product 조회
<br>

### GET CATEGORY
![getCategory](https://user-images.githubusercontent.com/43194732/85053730-ef599f80-b1d5-11ea-8bde-226af9b1a60d.PNG)
* category = "computer" 인 product들이 조회된 것을 확인 

<br><br>
<hr>

# UPDATE(PUT)

### BEFORE
![update_before](https://user-images.githubusercontent.com/43194732/85053758-fa143480-b1d5-11ea-9d07-5a9749f3090f.PNG)
* 수정 전의 id =1 proudct
<br>

### AFTER
![update](https://user-images.githubusercontent.com/43194732/85053805-07c9ba00-b1d6-11ea-993a-1d7a8bcc5aa6.PNG)
* id =1인 product의 수정된 내용을 확인 


<br><br>
<hr>

# DELETE

### BEFORE
![delete_before](https://user-images.githubusercontent.com/43194732/85053911-30ea4a80-b1d6-11ea-9021-b4c6fd125d29.PNG)
* delete 실행 전 모습
<br>

### DELETE
![delete](https://user-images.githubusercontent.com/43194732/85053864-1c0db700-b1d6-11ea-8025-8cef0d82be3e.PNG)
* **id=4** 인 product 제거 
* 제거 후 HttpStatus.NOT_CONTENT(204) 를 return 받음
<br>

### AFTER
![delete_after](https://user-images.githubusercontent.com/43194732/85053931-38a9ef00-b1d6-11ea-94b6-fc29e74c4db3.PNG)
* **id=4** 인 product가 제거된 것을 확인 