# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Fight Community API is a content-based community platform for combat sports fans. It supports two roles:
- **USER** — browse, post, comment, like
- **ADMIN** — manage boards, write news/columns

The project is in early MVP phase. The skeleton is in place but domain entities, repositories, services, and controllers have not yet been implemented.

## Commands

```bash
# Build
./gradlew build

# Run
./gradlew bootRun

# Test
./gradlew test

# Run a single test class
./gradlew test --tests "org.example.community.SomeTest"

# Clean build
./gradlew clean build -x test
```

The app requires a MySQL connection configured in `src/main/resources/application.properties` before it can start.

## Tech Stack

- Java 21, Spring Boot 4.0.6, Gradle
- Spring Data JPA + MySQL
- Spring Security (RBAC: USER / ADMIN)
- Spring Validation, Lombok
- JUnit 5 for tests

## Architecture

Layered architecture: Controller → Service → Repository (Spring Data JPA) → MySQL.

Planned core domains:

| Domain | Responsibility |
|--------|----------------|
| `User` | Registration, login/logout, profile, withdrawal |
| `Board` | Board CRUD (admin-managed) |
| `Post` | General posts (USER) and content posts (ADMIN: news/columns) |
| `Comment` | Comment CRUD |
| `PostLike` | Like/unlike on posts |

Expected package root: `org.example.community`

## MVP Scope

**In scope:** User auth, board management, post CRUD + search/filter, comments, likes.

**Explicitly out of scope for MVP:** view counts, hot posts, real-time chat, notifications, nested comments, OAuth2, video uploads, Elasticsearch, recommendation algorithm, fine-grained admin permissions.

## Authorization Policy

- Any authenticated user can write to free boards.
- Only ADMIN can create/edit boards and write news/column posts.
