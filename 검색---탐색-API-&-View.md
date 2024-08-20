# 검색 / 탐색 API & View

## 검색 / 탐색 API 목록
<aside>
1️⃣   전체 탐색 화면

- **Method**: GET
- **URL**: `/api/explore`
- **Description**: 게시물 최신순으로 제공하는 api
- **View Template**: `explore.html`
- **Request Parameters**: 없음
- **Response Status Code**:
    - `200 OK`: 성공적으로 탐색 화면 로드
    - `404 Not Found` : 탐색화면을 찾지 못하는 경우 에러페이지 로드
- **Response:**

```json
{
  "code": "200",
  "message": "Successfully loaded explore screen",
  "data": {
    "posts": [ /* 최신 포스트 리스트 */ ],
  }
}
```

```json
{
  "code": "404",
  "message": "Page not found"
}
```

</aside>

***
## 검색 / 탐색 View 목록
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