# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

# Project Overview

Fight Community Platform is a backend-focused content community platform for combat sports fans.

The platform supports:

- community discussion posts
- news/column content posts
- comments
- likes
- bookmarks
- board management

The project is currently in MVP phase and prioritizes:

- clean backend architecture
- maintainable domain structure
- explicit API design
- gradual scalability
- operational considerations
- performance testing

This project is intentionally backend-centric.  
Frontend implementation is not a primary concern during MVP development.

---

# Core Roles

## USER

General authenticated user.

Capabilities:

- create/edit/delete own posts
- create/edit/delete own comments
- like posts
- bookmark posts
- manage own profile

---

## ADMIN

Administrative role.

Capabilities:

- create/edit boards
- write content posts (news/columns)
- manage all posts
- manage all comments

---

# Tech Stack

## Backend

- Java 21
- Spring Boot 4.x
- Spring Security
- Spring Validation
- Spring Data JPA
- Lombok

## Database

- MySQL

## Infrastructure

- Docker
- Docker Compose

## Testing

- JUnit 5

---

# Authentication Policy

MVP uses Spring Security Session-Cookie authentication.

Reasons:

- lower implementation complexity
- more stable default security model
- avoids JWT refresh token / rotation complexity during MVP

JWT authentication is intentionally excluded from MVP.

Future scalability plan:

- externalize sessions using Redis Session when horizontal scaling becomes necessary

---

# Architecture Direction

The project uses:

- domain-oriented package structure
- layered architecture inside each domain

Structure example:

```text
org.example.community

 ├── global
 │
 ├── user
 │    ├── controller
 │    ├── service
 │    ├── repository
 │    ├── entity
 │    └── dto
 │
 ├── post
 │    ├── controller
 │    ├── service
 │    ├── repository
 │    ├── entity
 │    └── dto
 │
 ├── comment
 │
 ├── board
 │
 └── bookmark
```

Each domain should remain independently maintainable.

Avoid creating large centralized packages such as:

```text
controller/
service/
repository/
```

across the entire application.

---

# Service Layer Policy

Current MVP structure:

```text
Controller → Service → Repository
```

Rules:

- Controllers should contain minimal business logic
- Services contain business logic
- Repositories handle persistence only
- Services may reference multiple repositories if necessary
- Facade/application layers are intentionally NOT introduced during MVP
- Additional abstraction layers should only be introduced when complexity actually requires them

Avoid premature over-engineering.

---

# API Policy

Base URL:

```http
/api
```

Admin APIs:

```http
/api/admin/**
```

must be separated explicitly.

---

# API Response Policy

All APIs must use a unified response structure.

Example:

```java
public record ApiResponse<T>(
        boolean success,
        String code,
        String message,
        T data
) {
}
```

Guidelines:

- success responses must use ApiResponse<T>
- failure responses must use ApiResponse<T>
- HTTP status codes must be controlled explicitly using ResponseEntity
- business failures should throw exceptions
- exceptions should be handled globally using @RestControllerAdvice

Example error structure:

```java
public enum ErrorCode {

    POST_NOT_FOUND(HttpStatus.NOT_FOUND, "PT001", "게시글이 존재하지 않습니다.");

    private final HttpStatus httpStatus;
    private final String code;
    private final String message;
}
```

```java
public class CustomException extends RuntimeException {

    private final ErrorCode errorCode;
}
```

---

# Soft Delete Policy

Soft delete must be implemented using:

- @SQLDelete
- @SQLRestriction

Physical delete should generally be avoided during MVP.

Deleted resources:

- must not appear in normal user APIs
- may appear in admin APIs when necessary

---

# Security Policy

Authorization rules:

- USER can write only in GENERAL boards
- ADMIN can write in CONTENT boards
- only ADMIN can create/edit boards
- only authenticated users can write posts/comments
- users can modify/delete only their own resources
- ADMIN can manage all resources

---

# MVP Scope

## Included

- signup/login/logout
- profile management
- board management
- post CRUD
- comment CRUD
- post search
- likes
- bookmarks
- admin management APIs

---

## Excluded

The following features are intentionally excluded from MVP:

- view counts
- hot/popular posts
- nested comments
- notifications
- real-time chat
- OAuth2/social login
- video upload
- Elasticsearch
- recommendation algorithms
- fine-grained admin permissions
- like cancellation

Do not implement excluded features unless explicitly requested.

---

# Testing Policy

Testing requirements:

- service layer tests should be written
- new business features should include corresponding tests
- prioritize business logic verification over excessive boilerplate tests

Focus on:

- service unit tests
- business rule validation
- authorization validation
- repository behavior when necessary

---

# Database Policy

Use MySQL as primary database.

Important principles:

- design entities with future scalability in mind
- use proper indexing
- avoid N+1 issues
- prefer explicit fetch strategies
- pagination is required for list APIs
- soft delete must be considered in queries

---

# Performance & Operational Direction

This project is intended to evolve beyond simple CRUD practice.

Future goals include:

- Docker-based deployment
- CI/CD automation
- performance testing
- traffic handling improvements
- caching strategies
- operational monitoring

Performance testing may be performed using:

- Swagger/OpenAPI
- k6
- server-side metrics
- API response measurements

---

# Coding Guidelines

General principles:

- prefer readability over excessive abstraction
- avoid premature optimization
- avoid unnecessary design patterns
- keep methods focused and small
- prefer explicit naming
- prioritize maintainability

When generating code:

- follow existing package structure strictly
- keep domain boundaries clear
- avoid mixing responsibilities
- generate DTOs separately from entities
- avoid exposing entities directly through APIs

---

# Domain Overview

Expected core domains:

| Domain | Responsibility |
|---|---|
| User | Authentication, profile, withdrawal |
| Board | Board management |
| Post | Posts and content |
| Comment | Comments |
| PostLike | Post likes |
| Bookmark | User bookmarks |

---

# Reference Documents

Implementation must follow:

- `/docs/use-cases.md`
- `/docs/api-spec.md`
- `README.md`

If conflicts occur:

1. api-spec.md
2. use-cases.md
3. README.md

take priority in that order.