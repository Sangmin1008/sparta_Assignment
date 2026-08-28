# 한 줄 독서 기록 API (Reading Log API)

Spring Boot를 이용하여 클라이언트의 HTTP 요청을 처리하고 JSON 형태로 응답하는 기본 REST API입니다.
이 프로젝트는 데이터베이스 대신 Java의 내장 메모리(`Map`)를 사용하여 데이터를 임시 저장합니다.

## 구현 기능 (Features)

- **독서 기록 등록 API (POST `/api/books`)**
  - 책 제목과 코멘트를 받아 서버 메모리에 저장합니다.
- **독서 기록 전체 조회 API (GET `/api/books`)**
  - 메모리에 저장된 모든 독서 기록 목록을 반환합니다.

## 기술 스택 (Tech Stack)

- **Language:** Java
- **Framework:** Spring Boot
- **Storage:** Java `Map<Long, Book>` (In-memory)

## API 명세 (API Spec)

| 기능 | HTTP Method | URL | Request Body | Response |
| :--- | :--- | :--- | :--- | :--- |
| **독서 기록 등록** | `POST` | `/api/books` | `{"title": "아몬드", "comment": "..."}` | `{"id": 1, "title": "아몬드", "comment": "..."}` |
| **전체 기록 조회** | `GET` | `/api/books` | (없음) | `[{"id": 1, ...}, {"id": 2, ...}]` |

## API 테스트 결과 (Postman)

### 1. 독서 기록 등록 (POST)
<img width="1264" height="789" alt="result1" src="https://github.com/user-attachments/assets/bae5d589-bbf0-4ef1-979b-797f6b008398" />

### 2. 전체 기록 조회 (GET)
<img width="1270" height="790" alt="result2" src="https://github.com/user-attachments/assets/08c71c40-6394-4341-9e1a-59c9b39767d5" />

---
*본 프로젝트는 Spring Boot REST API 기본 동작 흐름(Controller -> DTO -> Entity -> Map Storage -> JSON Response) 학습을 위해 작성되었습니다.*
