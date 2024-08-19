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
## 게시물 / 댓글 / 답글 View 목록
### 📌 **아이디, 비밀번호 검증 View**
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