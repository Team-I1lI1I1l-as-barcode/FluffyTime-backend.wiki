# 북마크 API & View

## 북마크 API 목록
### 📌 **북마크 등록**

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
***

<aside>
📌 **북마크 삭제하기**

- **Method**: POST
- **URL**: `/api/bookmarks/delete/{bookmarkId}`
- **Description**:  북마크 ID를 통해 특정 북마크를 삭제합니다.
- **Request Parameters**:
    - `bookmarkId`: 삭제할 북마크 ID
- **Response Status Code**:
    - `200 OK`:  북마크 삭제 성공
</aside>
