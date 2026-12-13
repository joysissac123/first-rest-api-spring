# First REST API (Spring Boot)

Simple product REST API built with Spring Boot, Spring Data JPA and an in-memory H2 database.
Exercise 16, Task 2 at Akademia Finansów i Biznesu Vistula.

**Author:** Joys Issac

## Tech stack
Java 17+, Spring Boot 4.2.0, Spring Web, Spring Data JPA, H2, springdoc-openapi (Swagger UI), Maven

## Run
```bash
./mvnw spring-boot:run
```
App runs on http://localhost:8080

## Endpoints
| Method | Path | Status |
|---|---|---|
| POST | `/api/v1/products` | 201 |
| GET | `/api/v1/products` | 200 |
| GET | `/api/v1/products/{id}` | 200 |
| PUT | `/api/v1/products/{id}` | 200 |
| DELETE | `/api/v1/products/{id}` | 204 |

A missing product returns `404` with `{"message":"Product with 99 not found"}`.

## Useful links
- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 console: http://localhost:8080/console (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, no password)
