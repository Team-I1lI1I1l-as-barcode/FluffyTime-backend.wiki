# 좋아요 API & View

## 좋아요 API 목록
### 📌 **게시물 좋아요/취소 기능**
- **Method**: POST
- **URL**: `/api/likes/post/{postId}`
- **Description**: 게시글 좋아요/취소
- **Request Parameters**:
    - `postId` : 게시글 ID
    - `userId` : 유저 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 업데이트 성공
    - `404 Not Found` : 좋아요를 할 게시글 찾을 수 없음
    - `400 Bad Request` : 데이터 요청 잘못됨
- **Response:**
```json
{
    "code": 200
}
```
```json
{
  "code": "GE-002",
  "message": "게시글을 찾을 수 없습니다"
}
```
```json
{
  "code": 400
}
```
***
### 📌 **게시물 좋아요 목록 조회 **
- **Method**: GET
- **URL**: `/api/likes/post/{postId}/list`
- **Description**: 게시글 좋아요를 한 유저 목록 조회
- **Request Parameters**:
    - `postId` : 게시글 ID
- **Response Status Code**:
    - `200 OK`: 좋아요 한 유저 목록
- **Response:**
```json
{
  "data": {
    "likesuser": {
     "userId": 456,
     "nickname": "user1",
     ...
     }
   }
}
```