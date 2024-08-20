# 마이페이지 / 유저페이지 API & View

## 마이페이지 / 유저페이지 API 목록

### 📌 **마이페이지 정보 불러오기 API**
- **Method**: GET
- **URL**: `/api/mypage/info`
- **Description**: 마이페이지에 보여지는 유저 정보 가져오기
- **View Template**: 
- **Request Parameters**:
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : 요청한 유저의 마이페이지 정보 로드 성공
    - `404 not found`: 응답 코드, 메세지
    - `500 Internal Server Error`: 응답 코드, 메세지
- **Response**
```json
{
  "nickname": "User Nickname",
  "postList": "Post List",
  "followerCount" : "follower Count",
  "followCount" :  "follow Count",
  "petName" : "pet name",
  "petSex" : "Pet Sex",
  "petAge" : "Pet Age",
  "intro" : "User Intro",
  "fileUrl" : "profile Image Url"
}

```
``` json
{
  "code": "GE-001",
  "message": "유저를 찾을 수 없습니다."
}
```
``` json
{
  "code": "ME-001",
  "message": "마이페이지를 찾을 수 없습니다."
}
```
``` json
{
  "code": "GE-009",
  "message": "서버 에러"
}
```
***
## 마이페이지 / 유저페이지 View 목록

### 📌 ** 마이페이지 화면 View**
- **Method**: GET
- **URL**: `/mypage/{id}`
- **Description**: 마이페이지 페이지 로드
- **View Template**: mypages.html
- **Request Parameters**:
    - `nickname` : 유저 명
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 ok` : access token cookie, refresh token cookie
 