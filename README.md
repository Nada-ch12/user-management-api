# User Management API

A RESTful API built with Spring Boot for managing users.

## Technologies
- Java 21
- Spring Boot 4.0.6
- Spring Data JPA
- MySQL
- Lombok
- Spring Validation
- Swagger / OpenAPI 3
- Docker

## Features
- CRUD operations for users
- Input validation with meaningful error messages
- Global exception handling
- API documentation with Swagger
- Dockerized with Docker Compose

## Getting Started

### Option 1 — Run with Docker (recommended)
```bash
mvn clean package -DskipTests
docker-compose up
```

### Option 2 — Run locally

#### Prerequisites
- Java 21
- MySQL

#### Database Setup
```sql
CREATE DATABASE user_management;
```

#### Configuration
Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/user_management
spring.datasource.username=your_username
spring.datasource.password=your_password
```

#### Run
```bash
./mvnw spring-boot:run
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /users | Get all users |
| GET | /users/{id} | Get user by ID |
| POST | /users | Create a new user |
| PUT | /users/{id} | Update a user |
| DELETE | /users/{id} | Delete a user |

## API Documentation
Once the app is running, visit:
http://localhost:8080/swagger-ui/index.html

## Project Structure
src/main/java/com/nada/usermanagementapi/
├── controller/    # REST controllers
├── dto/           # Data Transfer Objects
├── entity/        # JPA entities
├── exception/     # Custom exceptions & global handler
├── repository/    # Spring Data JPA repositories
└── service/       # Business logic