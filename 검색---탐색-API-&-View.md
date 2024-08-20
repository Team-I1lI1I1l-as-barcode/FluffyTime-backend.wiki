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
<aside>
4️⃣   이름 검색

- **Method**: GET
- **URL**: `/api/search/names`
- **Description**: 이름 검색 화면
- **View Template**: `search.html`
- **Request Parameters**:
    - 작성자가 입력한 검색어 텍스트 값
- **Response Status Code**:
    - `200 OK`: 성공적으로 탐색 화면 로드
    - `400 Bad Request` : 검색어가 유효하지 않은 경우 (예: 비어있는 검색어)
- **Response:**

```json
{
  "code": "200",
  "message": "Successfully loaded name search results.",
  "data": {
    "query": "검색어",
    "results": [ /* 검색된 이름 기반 데이터 */ ]
  }
}
```

```json
{
  "code": "400",
  "message": "Invalid query"
}
```

</aside>
<aside>
5️⃣   계정 검색

- **Method**: GET
- **URL**: `/api/search/accounts`
- **Description**: 계정 검색 화면
- **View Template**: `search.html`
- **Request Parameters**:
    - 작성자가 입력한 검색어 텍스트 값
- **Response Status Code**:
    - `200 OK`: 성공적으로 탐색 화면 로드
    - `400 Bad Request` : 검색어가 유효하지 않은 경우 (예: 비어있는 검색어)
- **Response:**

```json
{
  "code": "200",
  "message": "Successfully loaded account search results.",
  "data": {
    "query": "검색어",
    "results": [ /* 검색된 계정 기반 데이터 */ ]
  }
}
```

```json
{
  "code": "400",
  "message": "Invalid query"
}
```
</aside>

