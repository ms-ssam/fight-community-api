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
* MVP 단계에서는 Spring Security 기반 Session-Cookie 인증 방식을 사용한다.
* 인증 상태는 서버 Session 기반으로 관리한다.
* JWT 인증은 MVP 범위에서 제외한다.

---

## 공통 응답 형식

```json
{
  "success": true,
  "code": "COMMON-200",
  "message": "Success",
  "data": {}
}
```

---

## 공통 에러 응답 형식

```json
{
  "success": false,
  "code": "POST-404",
  "message": "게시글이 존재하지 않습니다.",
  "data": null
}
```

---

## 예외 처리 정책

비즈니스 예외는 ErrorCode 기반으로 관리한다.

예시:

- POST_NOT_FOUND
- COMMENT_NOT_FOUND
- DUPLICATE_POST_LIKE
- DUPLICATE_BOOKMARK

비즈니스 예외는 CustomException을 통해 발생시키고,
@RestControllerAdvice 기반 전역 예외 처리 방식으로 응답한다.

---

## 공통 HTTP Status

| Status | 의미 |
|---|---|
| 200 OK | 요청 성공 |
| 201 Created | 생성 성공 |
| 204 No Content | 삭제/취소 성공 |
| 400 Bad Request | 잘못된 요청 |
| 401 Unauthorized | 인증 필요 |
| 403 Forbidden | 권한 없음 |
| 404 Not Found | 리소스 없음 |
| 409 Conflict | 중복 요청 |
| 500 Internal Server Error | 서버 오류 |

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
  "code": "AUTH-201",
  "message": "회원가입이 완료되었습니다.",
  "data": {
    "userId": 1,
    "email": "user@example.com",
    "nickname": "fightFan",
    "role": "USER"
  }
}
```

Errors:

* `400 Bad Request`
* `409 Conflict`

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

Policy:

* 로그인 성공 시 서버 Session을 생성한다.
* Session Cookie 기반 인증 상태를 유지한다.

Response: `200 OK`

```json
{
  "success": true,
  "code": "AUTH-200",
  "message": "로그인 성공",
  "data": {
    "userId": 1,
    "nickname": "fightFan",
    "role": "USER"
  }
}
```

Errors:

* `401 Unauthorized`
* `403 Forbidden`

---

## 1.3 로그아웃

```http
POST /api/auth/logout
```

Auth:

* 회원
* 관리자

Policy:

* 서버 측 Session을 만료 처리한다.
* Session Cookie를 무효화한다.

Response: `204 No Content`

---

# 2. 게시판 API

## 2.1 게시판 목록 조회

```http
GET /api/boards
```

Response:

```json
{
  "success": true,
  "code": "BOARD-200",
  "message": "게시판 목록 조회 성공",
  "data": [
    {
      "boardId": 1,
      "name": "자유게시판",
      "type": "GENERAL"
    }
  ]
}
```

---

## 2.2 관리자 게시판 생성

```http
POST /api/admin/boards
```

Auth:

* 관리자

---

# 3. 게시글 API

## 3.1 게시글 작성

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

Response:

```json
{
  "success": true,
  "code": "POST-201",
  "message": "게시글 작성 성공",
  "data": {
    "postId": 1,
    "title": "오늘 UFC 경기 어떻게 봤나요?"
  }
}
```

---

## 3.2 게시글 목록 조회

```http
GET /api/posts
```

Query Parameters:

| Name | Type | Description |
|---|---|---|
| boardId | long | 게시판 ID |
| keyword | string | 검색 키워드 |
| page | int | 페이지 번호 |
| size | int | 페이지 크기 |

---

## 3.3 게시글 상세 조회

```http
GET /api/posts/{postId}
```

---

## 3.4 게시글 수정

```http
PATCH /api/posts/{postId}
```

---

## 3.5 게시글 삭제

```http
DELETE /api/posts/{postId}
```

Policy:

* 게시글은 Soft Delete 기반으로 처리한다.
* Hibernate @SQLDelete + @SQLRestriction 기반 구현을 사용한다.

Response:

```http
204 No Content
```

---

## 3.6 관리자 게시글 목록 조회

```http
GET /api/admin/posts
```

---

## 3.7 관리자 게시글 상세 조회

```http
GET /api/admin/posts/{postId}
```

---

# 4. 댓글 API

## 4.1 댓글 작성

```http
POST /api/posts/{postId}/comments
```

---

## 4.2 댓글 목록 조회

```http
GET /api/posts/{postId}/comments
```

---

## 4.3 댓글 수정

```http
PATCH /api/comments/{commentId}
```

Auth:

* 회원
* 관리자

Policy:

* 관리자는 댓글 내용을 수정할 수 없다.
* 댓글 작성자 본인만 수정 가능하다.

---

## 4.4 댓글 삭제

```http
DELETE /api/comments/{commentId}
```

Policy:

* 댓글은 Soft Delete 기반으로 처리한다.
* Hibernate @SQLDelete + @SQLRestriction 기반 구현을 사용한다.

---

## 4.5 관리자 댓글 목록 조회

```http
GET /api/admin/comments
```

---

# 5. 추천 API

## 5.1 게시글 추천

```http
POST /api/posts/{postId}/likes
```

Errors:

* `409 Conflict`: DUPLICATE_POST_LIKE

---

## 5.2 게시글 추천 수 조회

```http
GET /api/posts/{postId}/likes/count
```

---

# 6. 북마크 API

## 6.1 게시글 북마크

```http
POST /api/posts/{postId}/bookmarks
```

Errors:

* `409 Conflict`: DUPLICATE_BOOKMARK

---

## 6.2 게시글 북마크 취소

```http
DELETE /api/posts/{postId}/bookmarks
```

---

## 6.3 내 북마크 목록 조회

```http
GET /api/users/me/bookmarks
```

---

# MVP 제외 API

```http
POST /api/posts/{postId}/views
GET /api/posts/popular
POST /api/posts/{postId}/comments/{commentId}/replies
POST /api/posts/{postId}/likes/cancel
GET /api/notifications
POST /api/oauth2/login
```