# API Specification

Fight Community Platform MVP API 명세서 초안이다.

본 문서는 `use-cases.md`를 기준으로 사용자 행위를 HTTP API로 변환한 문서이다.

---

# 공통 규칙

## Base URL

```http
/api
```

## 인증

* 비회원 접근 가능 API는 별도 인증 없이 호출할 수 있다.
* 회원 전용 API는 로그인한 사용자만 호출할 수 있다.
* 관리자 전용 API는 ADMIN 권한을 가진 사용자만 호출할 수 있다.

## 응답 형식

```json
{
  "success": true,
  "data": {},
  "message": null
}
```

## 에러 응답 형식

```json
{
  "success": false,
  "data": null,
  "message": "에러 메시지"
}
```

## 공통 HTTP Status

| Status                    | 의미                 |
| ------------------------- | ------------------ |
| 200 OK                    | 요청 성공              |
| 201 Created               | 생성 성공              |
| 204 No Content            | 삭제/취소 성공, 응답 본문 없음 |
| 400 Bad Request           | 잘못된 요청             |
| 401 Unauthorized          | 인증 필요              |
| 403 Forbidden             | 권한 없음              |
| 404 Not Found             | 리소스 없음             |
| 409 Conflict              | 중복 요청 또는 상태 충돌     |
| 500 Internal Server Error | 서버 오류              |

---

# 1. 인증 API

## 1.1 회원가입

```http
POST /api/auth/signup
```

Auth:

* 비회원

Request:

```json
{
  "email": "user@example.com",
  "password": "password1234",
  "nickname": "fightFan"
}
```

Response: `201 Created`

```json
{
  "success": true,
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "nickname": "fightFan",
    "role": "USER"
  },
  "message": null
}
```

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `409 Conflict`: 이미 가입된 이메일

---

## 1.2 로그인

```http
POST /api/auth/login
```

Auth:

* 비회원

Request:

```json
{
  "email": "user@example.com",
  "password": "password1234"
}
```

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "nickname": "fightFan",
    "role": "USER"
  },
  "message": null
}
```

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `401 Unauthorized`: 이메일 또는 비밀번호 불일치
* `403 Forbidden`: 탈퇴 처리된 회원

---

## 1.3 로그아웃

```http
POST /api/auth/logout
```

Auth:

* 회원
* 관리자

Response: `204 No Content`

Errors:

* `401 Unauthorized`: 인증 필요

---

# 2. 회원 API

## 2.1 내 정보 조회

```http
GET /api/users/me
```

Auth:

* 회원
* 관리자

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "nickname": "fightFan",
    "role": "USER"
  },
  "message": null
}
```

Errors:

* `401 Unauthorized`: 인증 필요

---

## 2.2 회원 정보 수정

```http
PATCH /api/users/me
```

Auth:

* 회원
* 관리자

Request:

```json
{
  "nickname": "newFightFan"
}
```

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "nickname": "newFightFan",
    "role": "USER"
  },
  "message": null
}
```

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `401 Unauthorized`: 인증 필요

---

## 2.3 회원 탈퇴

```http
DELETE /api/users/me
```

Auth:

* 회원
* 관리자

Response: `204 No Content`

Policy:

* 물리 삭제하지 않고 탈퇴 상태로 변경한다.
* 탈퇴 회원의 게시글과 댓글은 유지한다.

Errors:

* `401 Unauthorized`: 인증 필요

---

# 3. 게시판 API

## 3.1 게시판 목록 조회

```http
GET /api/boards
```

Auth:

* 비회원 가능

Query Parameters:

| Name | Type   | Required | Description              |
| ---- | ------ | -------- | ------------------------ |
| type | string | false    | 게시판 유형: GENERAL, CONTENT |

Response: `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "boardId": 1,
      "name": "자유게시판",
      "description": "격투 스포츠 자유 이야기",
      "type": "GENERAL"
    },
    {
      "boardId": 2,
      "name": "뉴스",
      "description": "격투 스포츠 뉴스",
      "type": "CONTENT"
    }
  ],
  "message": null
}
```

---

## 3.2 관리자 게시판 생성

```http
POST /api/admin/boards
```

Auth:

* 관리자

Request:

```json
{
  "name": "칼럼",
  "description": "격투 스포츠 칼럼",
  "type": "CONTENT"
}
```

Response: `201 Created`

```json
{
  "success": true,
  "data": {
    "boardId": 3,
    "name": "칼럼",
    "description": "격투 스포츠 칼럼",
    "type": "CONTENT",
    "active": true
  },
  "message": null
}
```

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 관리자 권한 필요
* `409 Conflict`: 중복된 게시판 이름

---

## 3.3 관리자 게시판 수정

```http
PATCH /api/admin/boards/{boardId}
```

Auth:

* 관리자

Path Variables:

| Name    | Type | Description |
| ------- | ---- | ----------- |
| boardId | long | 게시판 ID      |

Request:

```json
{
  "name": "칼럼",
  "description": "격투 스포츠 분석 칼럼",
  "active": true
}
```

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "boardId": 3,
    "name": "칼럼",
    "description": "격투 스포츠 분석 칼럼",
    "type": "CONTENT",
    "active": true
  },
  "message": null
}
```

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 관리자 권한 필요
* `404 Not Found`: 게시판 없음
* `409 Conflict`: 중복된 게시판 이름

---

# 4. 게시글 API

## 4.1 게시글 작성

```http
POST /api/posts
```

Auth:

* 회원
* 관리자

Request:

```json
{
  "boardId": 1,
  "title": "오늘 UFC 경기 어떻게 봤나요?",
  "content": "메인 이벤트가 인상적이었습니다."
}
```

Response: `201 Created`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "boardId": 1,
    "title": "오늘 UFC 경기 어떻게 봤나요?",
    "content": "메인 이벤트가 인상적이었습니다.",
    "author": {
      "userId": 1,
      "nickname": "fightFan"
    },
    "likeCount": 0,
    "createdAt": "2026-05-20T14:00:00",
    "updatedAt": "2026-05-20T14:00:00"
  },
  "message": null
}
```

Policy:

* 일반 회원은 GENERAL 게시판에만 작성할 수 있다.
* 관리자는 GENERAL, CONTENT 게시판 모두 작성할 수 있다.

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 작성 권한 없음
* `404 Not Found`: 게시판 없음

---

## 4.2 게시글 목록 조회

```http
GET /api/posts
```

Auth:

* 비회원 가능

Query Parameters:

| Name    | Type   | Required | Description       |
| ------- | ------ | -------- | ----------------- |
| boardId | long   | false    | 게시판 ID            |
| keyword | string | false    | 제목/본문 검색 키워드      |
| page    | int    | false    | 페이지 번호, 기본값 0     |
| size    | int    | false    | 페이지 크기, 기본값 20    |
| sort    | string | false    | 정렬 기준, 기본값 latest |

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "postId": 1,
        "boardId": 1,
        "boardName": "자유게시판",
        "title": "오늘 UFC 경기 어떻게 봤나요?",
        "authorNickname": "fightFan",
        "likeCount": 10,
        "createdAt": "2026-05-20T14:00:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1,
    "first": true,
    "last": true
  },
  "message": null
}
```

Policy:

* 삭제된 게시글은 노출하지 않는다.
* 관리용 내부 정보는 포함하지 않는다.

---

## 4.3 게시글 상세 조회

```http
GET /api/posts/{postId}
```

Auth:

* 비회원 가능

Path Variables:

| Name   | Type | Description |
| ------ | ---- | ----------- |
| postId | long | 게시글 ID      |

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "boardId": 1,
    "boardName": "자유게시판",
    "title": "오늘 UFC 경기 어떻게 봤나요?",
    "content": "메인 이벤트가 인상적이었습니다.",
    "author": {
      "userId": 1,
      "nickname": "fightFan"
    },
    "likeCount": 10,
    "bookmarkedByMe": false,
    "createdAt": "2026-05-20T14:00:00",
    "updatedAt": "2026-05-20T14:00:00"
  },
  "message": null
}
```

Policy:

* 삭제된 게시글은 조회할 수 없다.
* 비회원의 경우 `bookmarkedByMe`는 false 또는 null로 반환할 수 있다.

Errors:

* `404 Not Found`: 게시글 없음 또는 삭제된 게시글

---

## 4.4 게시글 수정

```http
PATCH /api/posts/{postId}
```

Auth:

* 회원
* 관리자

Request:

```json
{
  "title": "수정된 제목",
  "content": "수정된 본문입니다."
}
```

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "title": "수정된 제목",
    "content": "수정된 본문입니다.",
    "updatedAt": "2026-05-20T15:00:00"
  },
  "message": null
}
```

Policy:

* 일반 회원은 자신이 작성한 게시글만 수정할 수 있다.
* 관리자는 모든 게시글을 수정할 수 있다.
* 삭제된 게시글은 수정할 수 없다.

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 수정 권한 없음
* `404 Not Found`: 게시글 없음

---

## 4.5 게시글 삭제

```http
DELETE /api/posts/{postId}
```

Auth:

* 회원
* 관리자

Response: `204 No Content`

Policy:

* 일반 회원은 자신이 작성한 게시글만 삭제할 수 있다.
* 관리자는 모든 게시글을 삭제할 수 있다.
* 게시글은 soft delete 처리한다.

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 삭제 권한 없음
* `404 Not Found`: 게시글 없음

---

## 4.6 관리자 게시글 목록 조회

```http
GET /api/admin/posts
```

Auth:

* 관리자

Query Parameters:

| Name    | Type   | Required | Description     |
| ------- | ------ | -------- | --------------- |
| boardId | long   | false    | 게시판 ID          |
| keyword | string | false    | 제목/본문 검색 키워드    |
| status  | string | false    | ACTIVE, DELETED |
| page    | int    | false    | 페이지 번호          |
| size    | int    | false    | 페이지 크기          |

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "postId": 1,
        "boardId": 1,
        "boardName": "자유게시판",
        "title": "오늘 UFC 경기 어떻게 봤나요?",
        "author": {
          "userId": 1,
          "email": "user@example.com",
          "nickname": "fightFan"
        },
        "status": "ACTIVE",
        "deleted": false,
        "likeCount": 10,
        "createdAt": "2026-05-20T14:00:00",
        "updatedAt": "2026-05-20T14:00:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  },
  "message": null
}
```

Policy:

* 삭제된 게시글도 조회할 수 있다.
* 일반 사용자용 목록보다 더 많은 관리 정보를 반환한다.

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 관리자 권한 필요

---

## 4.7 관리자 게시글 상세 조회

```http
GET /api/admin/posts/{postId}
```

Auth:

* 관리자

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "boardId": 1,
    "boardName": "자유게시판",
    "title": "오늘 UFC 경기 어떻게 봤나요?",
    "content": "메인 이벤트가 인상적이었습니다.",
    "author": {
      "userId": 1,
      "email": "user@example.com",
      "nickname": "fightFan",
      "status": "ACTIVE"
    },
    "status": "ACTIVE",
    "deleted": false,
    "likeCount": 10,
    "createdAt": "2026-05-20T14:00:00",
    "updatedAt": "2026-05-20T14:00:00"
  },
  "message": null
}
```

Policy:

* 삭제된 게시글도 조회할 수 있다.
* 관리용 내부 정보를 포함한다.

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 관리자 권한 필요
* `404 Not Found`: 게시글 없음

---

# 5. 댓글 API

## 5.1 댓글 작성

```http
POST /api/posts/{postId}/comments
```

Auth:

* 회원
* 관리자

Request:

```json
{
  "content": "좋은 글 감사합니다."
}
```

Response: `201 Created`

```json
{
  "success": true,
  "data": {
    "commentId": 1,
    "postId": 1,
    "content": "좋은 글 감사합니다.",
    "author": {
      "userId": 1,
      "nickname": "fightFan"
    },
    "createdAt": "2026-05-20T14:10:00",
    "updatedAt": "2026-05-20T14:10:00"
  },
  "message": null
}
```

Policy:

* 삭제된 게시글에는 댓글을 작성할 수 없다.
* 대댓글은 MVP에서 제외한다.

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `401 Unauthorized`: 인증 필요
* `404 Not Found`: 게시글 없음

---

## 5.2 댓글 목록 조회

```http
GET /api/posts/{postId}/comments
```

Auth:

* 비회원 가능

Query Parameters:

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| page | int  | false    | 페이지 번호      |
| size | int  | false    | 페이지 크기      |

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "commentId": 1,
        "postId": 1,
        "content": "좋은 글 감사합니다.",
        "author": {
          "userId": 1,
          "nickname": "fightFan"
        },
        "createdAt": "2026-05-20T14:10:00",
        "updatedAt": "2026-05-20T14:10:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  },
  "message": null
}
```

Policy:

* 삭제된 댓글은 MVP 단계에서 목록에서 제외한다.
* 작성일 오름차순으로 정렬한다.

Errors:

* `404 Not Found`: 게시글 없음

---

## 5.3 댓글 수정

```http
PATCH /api/comments/{commentId}
```

Auth:

* 회원

Request:

```json
{
  "content": "수정된 댓글입니다."
}
```

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "commentId": 1,
    "content": "수정된 댓글입니다.",
    "updatedAt": "2026-05-20T15:00:00"
  },
  "message": null
}
```

Policy:

* 댓글 작성자 본인만 수정할 수 있다.
* 관리자는 댓글 내용을 수정하지 않고 삭제만 한다.
* 삭제된 댓글은 수정할 수 없다.

Errors:

* `400 Bad Request`: 입력값 검증 실패
* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 수정 권한 없음
* `404 Not Found`: 댓글 없음

---

## 5.4 댓글 삭제

```http
DELETE /api/comments/{commentId}
```

Auth:

* 회원
* 관리자

Response: `204 No Content`

Policy:

* 일반 회원은 자신이 작성한 댓글만 삭제할 수 있다.
* 관리자는 모든 댓글을 삭제할 수 있다.
* 댓글은 soft delete 처리한다.

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 삭제 권한 없음
* `404 Not Found`: 댓글 없음

---

## 5.5 관리자 댓글 목록 조회

```http
GET /api/admin/comments
```

Auth:

* 관리자

Query Parameters:

| Name    | Type   | Required | Description     |
| ------- | ------ | -------- | --------------- |
| postId  | long   | false    | 게시글 ID          |
| userId  | long   | false    | 작성자 ID          |
| status  | string | false    | ACTIVE, DELETED |
| keyword | string | false    | 댓글 내용 검색        |
| page    | int    | false    | 페이지 번호          |
| size    | int    | false    | 페이지 크기          |

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "commentId": 1,
        "postId": 1,
        "content": "좋은 글 감사합니다.",
        "author": {
          "userId": 1,
          "email": "user@example.com",
          "nickname": "fightFan"
        },
        "status": "ACTIVE",
        "deleted": false,
        "createdAt": "2026-05-20T14:10:00",
        "updatedAt": "2026-05-20T14:10:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  },
  "message": null
}
```

Errors:

* `401 Unauthorized`: 인증 필요
* `403 Forbidden`: 관리자 권한 필요

---

# 6. 추천 API

## 6.1 게시글 추천

```http
POST /api/posts/{postId}/likes
```

Auth:

* 회원
* 관리자

Response: `201 Created`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "likeCount": 11
  },
  "message": null
}
```

Policy:

* 하나의 회원은 하나의 게시글에 한 번만 추천할 수 있다.
* 추천 취소는 MVP에서 제외한다.
* 삭제된 게시글에는 추천할 수 없다.

Errors:

* `401 Unauthorized`: 인증 필요
* `404 Not Found`: 게시글 없음
* `409 Conflict`: 이미 추천한 게시글

---

## 6.2 게시글 추천 수 조회

```http
GET /api/posts/{postId}/likes/count
```

Auth:

* 비회원 가능

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "likeCount": 11
  },
  "message": null
}
```

Policy:

* 게시글 목록/상세 응답에도 추천 수를 포함할 수 있다.

Errors:

* `404 Not Found`: 게시글 없음

---

# 7. 북마크 API

## 7.1 게시글 북마크

```http
POST /api/posts/{postId}/bookmarks
```

Auth:

* 회원
* 관리자

Response: `201 Created`

```json
{
  "success": true,
  "data": {
    "postId": 1,
    "bookmarked": true
  },
  "message": null
}
```

Policy:

* 하나의 회원은 하나의 게시글을 한 번만 북마크할 수 있다.
* 삭제된 게시글은 북마크할 수 없다.

Errors:

* `401 Unauthorized`: 인증 필요
* `404 Not Found`: 게시글 없음
* `409 Conflict`: 이미 북마크한 게시글

---

## 7.2 게시글 북마크 취소

```http
DELETE /api/posts/{postId}/bookmarks
```

Auth:

* 회원
* 관리자

Response: `204 No Content`

Policy:

* 자신이 북마크한 게시글만 북마크 취소할 수 있다.

Errors:

* `401 Unauthorized`: 인증 필요
* `404 Not Found`: 북마크하지 않은 게시글 또는 게시글 없음

---

## 7.3 내 북마크 목록 조회

```http
GET /api/users/me/bookmarks
```

Auth:

* 회원
* 관리자

Query Parameters:

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| page | int  | false    | 페이지 번호      |
| size | int  | false    | 페이지 크기      |

Response: `200 OK`

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "bookmarkId": 1,
        "postId": 1,
        "boardId": 1,
        "boardName": "자유게시판",
        "title": "오늘 UFC 경기 어떻게 봤나요?",
        "authorNickname": "fightFan",
        "likeCount": 10,
        "bookmarkedAt": "2026-05-20T14:30:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  },
  "message": null
}
```

Policy:

* 본인의 북마크 목록만 조회할 수 있다.
* 삭제된 게시글은 북마크 목록에 노출하지 않는다.
* 최신 북마크순으로 정렬한다.

Errors:

* `401 Unauthorized`: 인증 필요

---

# 8. MVP 제외 API

초기 MVP에서는 아래 API를 제공하지 않는다.

```http
POST /api/posts/{postId}/views
GET /api/posts/popular
POST /api/posts/{postId}/comments/{commentId}/replies
POST /api/posts/{postId}/likes/cancel
GET /api/notifications
POST /api/oauth2/login
```

Excluded Features:

* 조회수 증가
* 인기글 조회
* 대댓글
* 추천 취소
* 알림
* 소셜 로그인
