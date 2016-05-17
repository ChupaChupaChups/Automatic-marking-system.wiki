# [RESTfull API](https://spoqa.github.io/2012/02/27/rest-introduction.html) 엄수!
[설계 가이드](http://bcho.tistory.com/953)

***

# 페이지

## 1. 문제

### GET /problems/_**<문제 번호>**_ HTTP/1.1

- _**<문제 번호>**_에 해당하는 문제 조회

### GET /problems/ HTTP/1.1

- 모든 문제들을 한번에 조회


## 2. 답안 제출

### GET /problems/_**<문제 번호>**_/_**<사용자 ID>**_ HTTP/1.1

- _**<사용자 ID>**_가 _**<문제 번호>**_에 제출하는 페이지


## 3. 메인

### GET /index HTTP/1.1

- 로그인 페이지. 이미 로그인 돼있다면 문제 목록으로 리다이렉트

***

# 기능


## 1. 문제

### DELETE /problems/_**<문제 번호>**_ HTTP/1.1

- _**<문제 번호>**_에 해당하는 문제 삭제

### PUT /problems/_**<문제 번호>**_ HTTP/1.1

- _**<문제 번호>**_에 해당하는 문제를 _http request_의 _payload_로 업데이트

### POST /problems/ HTTP/1.1

- 새로운 문제를 _http request_의 _payload_로 등록


## 2. 답안 제출

### POST /problems/_**<문제 번호>**_/_**<사용자 ID>**_ HTTP/1.1

- _**<사용자 ID>**_가 _**<문제 번호>**_에 답안을 제출


## 3. 로그인

### POST /login HTTP/1.1

- _**Http request**_의 _**payload**_로 로그인

## 4. 로그아웃

### GET /logout HTTP/1.1

- 로그아웃 후 /index로 리다이렉트

## 5. Drag & Drop

- https://protonet.com/blog/html5-experiment-drag-drop-of-folders/
- https://css-tricks.com/drag-and-drop-file-uploading/