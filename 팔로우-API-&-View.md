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

<aside>
2️⃣   팔로우 취소

- **Method**: POST
- **URL**: `/api/follow/remove`
- **Description**: 팔로우 취소 기능
- **View Template**: 없음
- **Request Parameters**:
    - `followingUserId` : 현재 유저 ID (팔로우 취소하는 사람의 ID)
    - `followedUserNickname` : 상대 유저 닉네임 (팔로우 취소 당하는 사람의 닉네임)
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 OK`: 팔로우 취소 성공
    - `400 Bad Request`: 팔로우 취소 실패
</aside>

<aside>
3️⃣   팔로우 단건 조회

- **Method**: GET
- **URL**: `/api/follow/status`
- **Description**: 현재 로그인 한 유저가 대상 유저를 팔로우 했는지 확인
- **View Template**: 없음
- **Request Parameters**:
    - `nickname` : 대상 유저 닉네임
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 OK`: 성공적으로 단건 조회 성공
    - `400 Bad Request` : 단건 조회 실패
- **Response:**
    
    ```json
    {
    		"isFollowing": true
    }
    ```
    
</aside>

<aside>
4️⃣     팔로워 및 팔로잉 수 조회

- **Method**: GET
- **URL**: `/api/follow/count/{nickname}`
- **Description**: 대상 유저의 팔로우 / 팔로잉 하는 유저 수를 조회
- **View Template**: 없음
- **Request Parameters**:
    - `nickname` : 대상 유저 닉네임
    - `followerCount` : 팔로우 유저 수
    - `followingCount` : 팔로잉 유저 수
- **Response Status Code**:
    - `200 OK`: 성공적으로 팔로우 / 팔로잉 유저 수 조회
    - `400 Bad Request` : 팔로우 / 팔로잉 유저 수 조회 실패
- **Response:**

```json
{
		"followerCount": 1234,
		"followingCount": 5678
}
```

</aside>

<aside>
5️⃣   팔로워 목록 조회

- **Method**: GET
- **URL**: `/api/follow/search/followers/{nickname}`
- **Description**: 팔로워 목록 조회 기능
- **View Template**: 없음
- **Request Parameters**:
    - `nickname` : 조회 대상 유저 닉네임
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 OK`: 성공적으로 목록 조회
    - `400 Bad Request` : 목록 조회 실패
- **Response:**

```json
{
	  {
		  "myUserId": 23,
		  "targetUserId": 7,
		  "nickname": "test1234",
		  "profileImageUrl": "	https://fluffytime-bucket-kkh.s3.ap-northeast-2.am…2f806c0-62ba-4964-87e0-b85ffe48b317_IMG_0133.jpeg",
		  "intro": "안녕하세요~~"
	  },
	  ...
}
```

</aside>

<aside>
6️⃣   팔로잉 목록 조회

- **Method**: GET
- **URL**: `/api/follow/search/followings/{nickname}`
- **Description**: 팔로잉 목록 조회 기능
- **View Template**: 없음
- **Request Parameters**:
    - `nickname` : 조회 대상 유저 닉네임
    - `HttpServletRequest` : 클라이언트의 HTTP 요청
- **Response Status Code**:
    - `200 OK`: 성공적으로 목록 조회
    - `400 Bad Request` : 목록 조회 실패
- **Response:**

```json
{
	  {
		  "myUserId": 23,
		  "targetUserId": 7,
		  "nickname": "test1234",
		  "profileImageUrl": "	https://fluffytime-bucket-kkh.s3.ap-northeast-2.am…2f806c0-62ba-4964-87e0-b85ffe48b317_IMG_0133.jpeg",
		  "intro": "안녕하세요~~"
	  },
	  ...
}
```

</aside>
