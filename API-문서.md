### APIs

📂 User
|기능|Method|URL|Request|Response|
|------|---|---|---|---|
|회원가입|POST|/signup|{"username": "string", "password": "string", "email": "string", "admin": true, "adminToken": "string"}|result: 200 OK|
|중복ID확인|POST|/user/availability|{"id": "string"}|result: 200 OK|
|로그인|POST|/login|{"username": "string", "password": "string", "nickname": "string", "imgUrl": "string"}|result: 200 OK|
|카카오로그인|POST|/login/kakao|{"token": "string"}|result: 200 OK|

📂 Feed
|기능명|Method|URL|Request|Response|
|------|---|---|---|---|
|피드 저장|POST|/feed|{"title": "string", "content": "string", "tags": "string", "username": "string", "image": "string"}|result: 200 OK|
|피드 전체조회|GET|/feed/list|-|result: 200 OK{"createdAt": "string", "modifiedAt": "string", "id": "int", "title": "string", "content": "string", "tags": "string", "imageUrl": "string", "username": "string", comments[...], tags[...], user User{...}}|
|피드 상세조회|GET|/feed/{id}|{"feed_id": "string"}|result: 200 OK{"createdAt": "string", "modifiedAt": "string", "id": "int", "title": "string", "content": "string", "tags": "string", "imageUrl": "string", "username": "string", comments[...], tags[...], user User{...}}|
|피드 수정하기|PUT|/feed/{id}|{"title": "string", "content": "string", "tags": "string", "username": "string", "image": "string"}|result: 200 OK|
|피드 삭제하기|DELETE|/feed/{id}|{"feed_id": "string"}|result: 200 OK|

📂 QnA
|기능명|Method|URL|Request|Response|
|------|---|---|---|---|
|게시판 작성|POST|/qna|{"title": "string", "content": "string", "username": "string"}|result: 200 OK|
|게시판 전체조회|GET|/qna|-|result: 200 OK{"createdAt": "string", "modifiedAt": "string", "id": "int", "title": "string", "content": "string", "username": "string", comments[...], user User{...}}|
|게시판 상세조회|GET|/qna/{id}|{"qna_id": "string"}|result: 200 OK{"createdAt": "string", "modifiedAt": "string", "id": "int", "title": "string", "content": "string", "username": "string", comments[...], user User{...}}|
|게시판 수정하기|PUT|/qna/{id}|{"title": "string", "content": "string", "username": "string"}|result: 200 OK|
|게시판 삭제하기|DELETE|/qna/{id}|{"qna_id": "string"}|result: 200 OK|

***



### ERD

<img width="888" alt="스크린샷 2021-12-28 오후 5 25 25" src="https://user-images.githubusercontent.com/90806892/147730451-41f4a827-2800-44c6-a204-653b73e7567a.png">


> 
***
