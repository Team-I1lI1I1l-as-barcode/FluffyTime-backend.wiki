# 팔로우 API & View

## 팔로우 API 목록
<aside>
1️⃣   팔로우 등록

- **Method**: POST
- **URL**: `/api/follow/add`
- **Description**: 팔로우 기능
- **View Template**: 없음
- **Request Parameters**:
    - `followingUserId` : 현재 유저 ID (팔로우 하는 사람의 ID)
    - `followedUserNickname` : 상대 유저 닉네임 (팔로우 당하는 사람의 닉네임)
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `201 Created`: 팔로우 등록 성공
    - `400 Bad Request` : 팔로우 등록 실패
</aside>
