# 게시물 / 댓글 / 답글 API & View

## 게시물 / 댓글 / 답글 API 목록
### 📌 **아이디, 비밀번호 검증 API**
- **Method**: POST
- **URL**: `/api/users/login`
- **Description**: 로그인 / 아이디(이메일), 비밀번호 검증
- **View Template**: x
- **Request Parameters**:
    - `email` : ID(이메일)
    - `password` : 비밀번호
- **Response Status Code**:
    - `200 ok` : access token cookie, refresh token cookie
    - `400 bad request` : 응답 코드, 메세지
    - `404 not found`: 응답 코드, 메세지
    - `401 unauthorized`: 응답 코드, 메세지
- **Response**
```json
{
    "code": "GE-010",
    "message": "잘못된 요청"
}
```
***
### 📌 **댓글 등록**

- **Method**: GET
- **URL**: `/api/comments/reg`
- **Description**: 댓글 등록
- **View Template:** X
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
    - `content` : 댓글 내용
    - `createdAt` : 댓글 생성일자
- **Response Status Code**:
    - `201 Created`: 댓글 등록 성공
    - `400 Bad Request`: 입력 값 오류
- **Response:**
```json
{
    "code": 201,
    "message": "댓글 등록 성공!"
}
```
```json
{
    "code": 400,
    "message": "댓글 등록 실패!"
}
```
***
### 📌 **댓글 삭제**

- **Method**: DELETE
- **URL**: `/api/comments/delete/{commentId}`
- **Description**: 댓글 삭제
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 댓글 삭제 성공
    - `400 Bad Request`: 댓글 아이디 값 잘못됨
- **Response**:
```json
{
    "code": 200
}
```
```json
{
    "code": 400
}
```
***
### 📌 **댓글 수정**

- **Method**: PUT
- **URL**: `/api/comments/edit/{commentId}`
- **Description**: 댓글 수정
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 댓글 수정 성공
    - `400 Bad Request`: 댓글 아이디 값 잘못됨
- **Response**:
```json
{
    "code": 200
}
```
```json
{
    "code": 400
}
```
***
### 📌 **댓글 조회**

- **Method**: GET
- **URL**: `/api/comments/post/{postId}`
- **Description**: 댓글 목록 조회
- **View Template**: X
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 OK`: 댓글 목록 (Array)
- **Response**:
```json
{
  "code": 200,
  "message": "댓글 조회 성공!"
  "data": {
		"comment": {
		"commentId": 1,
		"postId": 1,
		"content": "content",
		"createdAt": "2024-07-30",
		...
		}
	}
}
```
***
### 📌 **답글 등록**

- **Method**: GET
- **URL**: `/api/replies/reg`
- **Description**: 답글 등록
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
    - `userId` : 유저 ID
    - `content` : 답글 내용
    - `createdAt` : 답글 생성일자
- **Response Status Code**:
    - `201 Created`: 답글 작성 성공
- **Response:**
```json
{
    "code": 201
}
```
***
### 📌 **답글 삭제**

- **Method**: DELETE
- **URL**: `/api/replies/delete/{replyId}`
- **Description**: 답글 삭제
- **View Template**:
- **Request Parameters**:
    - `replyId` : 답글 ID
- **Response Status Code**:
    - `200 OK`: 답글 삭제 성공
    - `400 Bad Request`: 답글 아이디 요청 잘못됨
- **Response:**
```json
{
    "code": 200
}
```
```json
{
    "code": 400
}
```
***
### 📌 **답글 수정**

- **Method**: PUT
- **URL**: `/api/replies/edit/{replyId}`
- **Description**: 댓글 수정
- **View Template**: X
- **Request Parameters**:
    - `replyId` : 답글 ID
- **Response Status Code**:
    - `200 OK`: 답글 수정 성공
    - `400 Bad Request`: 답글 아이디 요청 잘못됨
- **Response**:
```json
{
    "code": 200
}
```
```json
{
    "code": 400
}
```
***
### 📌 **답글 조회**

- **Method**: GET
- **URL**: `/api/replies/comment/{commentId}`
- **Description**: 답글 목록 조회
- **View Template**: X
- **Request Parameters**:
    - `commentId` : 댓글 ID
- **Response Status Code**:
    - `200 OK`: 답글 목록
- **Response**:
```json
{
    {
  "code": 200,
  "message": "답글 조회 성공!"
  "data": {
		"reply": {
		"replyId": 1,
		"commentId": 1,
		"content": "content",
		"createdAt": "2024-07-30",
		...
		}
	}
}
}
```