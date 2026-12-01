# E-Commerce User Authentication Service

> The user authentication and identity microservice of an e-commerce clone, built with **Spring Boot 3.2**, **Spring Security**, **JWT**, **MySQL**, **Kafka** and **Eureka**.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen)
![MySQL](https://img.shields.io/badge/DB-MySQL-blue)
![Kafka](https://img.shields.io/badge/Messaging-Kafka-black)
![Build](https://img.shields.io/badge/Build-Maven-red)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Features](#2-features)
3. [Tech Stack](#3-tech-stack)
4. [System Architecture](#4-system-architecture)
5. [Project Structure](#5-project-structure)
6. [Data Model](#6-data-model)
7. [API Reference](#7-api-reference)
8. [Flow Diagrams](#8-flow-diagrams)
9. [Design Document](#9-design-document)
10. [Configuration](#10-configuration)
11. [Getting Started](#11-getting-started)
12. [Testing the APIs](#12-testing-the-apis)
13. [Known Issues and Improvement Roadmap](#13-known-issues-and-improvement-roadmap)
14. [Author](#14-author)

---

## 1. Overview

This service owns everything related to **who a user is** in the e-commerce platform:

- registering new users,
- authenticating them with email and password,
- issuing and validating **JWT** tokens,
- tracking login **sessions** in the database,
- publishing a **welcome-email event** to Kafka when a user signs up,
- registering itself with **Eureka** so other services (product, cart, order and so on) can discover it,
- hosting a **Spring Authorization Server** (OAuth2 / OpenID Connect) setup for experimenting with standards-based auth.

Other microservices call `POST /auth/validateToken` to check whether a token presented by a client is genuine and still active.

---

## 2. Features

| Area | Capability |
|------|------------|
| Sign up | Create a user with email and password. Passwords are hashed with **BCrypt**. Duplicate emails are rejected. |
| Login | Email and password login (plain response) and email and password login that issues a **JWT**. |
| Token | HS256-signed JWT carrying `email`, `roles`, `iat` and `expiry` claims. |
| Session management | Every JWT login is stored as a `Session` row (`ACTIVE` or `IN_ACTIVE`) so tokens can be invalidated server-side. |
| Token validation | Checks the session in the DB, the signature, the expiry and that the email in the token matches the user. |
| Roles | Many-to-many `User` and `UserRole` model (the foundation for RBAC). |
| Eventing | A welcome email message is published to the Kafka topic `sendEmail` on sign-up. |
| Service discovery | Registers with a Eureka server at startup. |
| OAuth2 / OIDC | Spring Authorization Server configured with an in-memory registered client. |
| Error handling | Central `@RestControllerAdvice` for exceptions. |

---

## 3. Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java 17 |
| Framework | Spring Boot 3.2.5 (Web, Data JPA, Security) |
| Auth | BCrypt, JJWT 0.12.5, Spring Authorization Server (OAuth2 / OIDC) |
| Database | MySQL 8 (via Hibernate / JPA, `ddl-auto=update`) |
| Messaging | Apache Kafka (`spring-kafka` 3.2.1) |
| Discovery | Spring Cloud Netflix Eureka Client 4.1.0 |
| Utilities | Lombok, Spring DevTools |
| Build | Maven (wrapper included) |

---

## 4. System Architecture

### 4.1 Where this service fits

```mermaid
flowchart LR
    Client["Web / Mobile Client"] --> GW["API Gateway (optional)"]
    GW --> UAS

    subgraph Platform["E-Commerce Microservices"]
        UAS["User Authentication Service<br/>(this repo)"]
        PS["Product Service"]
        CS["Cart Service"]
        OS["Order Service"]
        ES["Email / Notification Service"]
    end

    EUR[("Eureka Server<br/>:8761")]
    DB[("MySQL<br/>ecommerce_user_service")]
    KAFKA{{"Kafka<br/>topic: sendEmail"}}

    UAS -- "register / heartbeat" --> EUR
    PS -- "discover" --> EUR
    CS -- "discover" --> EUR
    OS -- "discover" --> EUR

    UAS -- "JPA (users, sessions, roles)" --> DB
    UAS -- "welcome email event" --> KAFKA
    KAFKA --> ES

    PS -. "POST /auth/validateToken" .-> UAS
    CS -. "POST /auth/validateToken" .-> UAS
    OS -. "POST /auth/validateToken" .-> UAS
```

### 4.2 Internal layered architecture

```mermaid
flowchart TB
    subgraph Web["Web layer"]
        AC["AuthController<br/>/auth/**"]
        UC["UserController<br/>/users/**"]
        CA["ControllerAdvice<br/>global exception handler"]
    end

    subgraph Service["Service layer"]
        AS["AuthService"]
        US["UserService"]
    end

    subgraph Data["Persistence layer"]
        UR["UserRepository"]
        SR["SessionRepository"]
    end

    subgraph Infra["Infrastructure / Security"]
        KP["KafkaProducerClient"]
        SC["SecurityConfig<br/>(OAuth2 Authorization Server)"]
        SS["SecuritySecurity<br/>(BCrypt bean, default chain)"]
        CUD["CustomUserDetailService"]
        CV["Conversion (Entity to DTO)"]
    end

    AC --> AS
    AC --> CV
    UC --> US
    UC --> CV
    AS --> UR
    AS --> SR
    AS --> KP
    US --> UR
    CUD --> UR
    UR --> MySQL[("MySQL")]
    SR --> MySQL
    KP --> Kafka{{"Kafka"}}
```

### 4.3 Package responsibilities

| Package | Responsibility |
|---------|----------------|
| `controllers` | REST endpoints (`AuthController`, `UserController`) |
| `controllers.advice` | Global exception to HTTP response mapping |
| `services` | Business logic (`AuthService`, `UserService`) |
| `Repositories` | Spring Data JPA interfaces |
| `models` / `models.enums` | JPA entities and the `SessionState` enum |
| `dtos` | Request and response objects (decoupled from entities) |
| `exceptions` | Custom runtime exceptions |
| `clients` | Outbound integrations (Kafka producer) |
| `springSecurity` | Security configuration, `UserDetails` adapter and OAuth2 server config |
| `util` | `Conversion` helper (User to UserDto) |

---

## 5. Project Structure

```text
UserAuthenticationService
├── pom.xml
├── mvnw / mvnw.cmd
└── src
    ├── main
    │   ├── java/com/ecommerce/userauthenticationservice
    │   │   ├── UserAuthenticationServiceApplication.java
    │   │   ├── clients
    │   │   │   └── KafkaProducerClient.java
    │   │   ├── controllers
    │   │   │   ├── AuthController.java
    │   │   │   ├── UserController.java
    │   │   │   └── advice/ControllerAdvice.java
    │   │   ├── dtos
    │   │   │   ├── EmailDto.java
    │   │   │   ├── LoginRequestDto.java
    │   │   │   ├── SignUpRequestDto.java
    │   │   │   ├── UserDto.java
    │   │   │   └── ValidateTokenRequestDto.java
    │   │   ├── exceptions
    │   │   │   ├── InvalidLoginPassword.java
    │   │   │   ├── UserAlreadyExistsDuringSignUpException.java
    │   │   │   └── UserNotExistDuringLoginException.java
    │   │   ├── models
    │   │   │   ├── BaseModel.java
    │   │   │   ├── User.java
    │   │   │   ├── UserRole.java
    │   │   │   ├── Session.java
    │   │   │   └── enums/SessionState.java
    │   │   ├── Repositories
    │   │   │   ├── UserRepository.java
    │   │   │   └── SessionRepository.java
    │   │   ├── services
    │   │   │   ├── AuthService.java
    │   │   │   └── UserService.java
    │   │   ├── springSecurity
    │   │   │   ├── SecurityConfig.java
    │   │   │   ├── SecuritySecurity.java
    │   │   │   ├── models/CustomUserDetails.java
    │   │   │   └── services/CustomUserDetailService.java
    │   │   └── util/Conversion.java
    │   └── resources/application.properties
    └── test/java/.../UserAuthenticationServiceApplicationTests.java
```

---

## 6. Data Model

### 6.1 Entity-relationship diagram

```mermaid
erDiagram
    USER ||--o{ SESSION : "has many"
    USER }o--o{ USER_ROLE : "user_role_mapping"

    USER {
        bigint id PK
        varchar email
        varchar password "BCrypt hash"
    }
    USER_ROLE {
        bigint id PK
        varchar value "e.g. ADMIN, CUSTOMER"
    }
    SESSION {
        bigint id PK
        varchar token "JWT"
        int session_state "0=IN_ACTIVE, 1=ACTIVE"
        bigint user_id FK
    }
    USER_ROLE_MAPPING {
        bigint user_id FK
        bigint role_id FK
    }
```

### 6.2 Class diagram

```mermaid
classDiagram
    class BaseModel {
        <<MappedSuperclass>>
        -Long id
    }
    class User {
        -String email
        -String password
        -Set~UserRole~ userRoleSet
        -Set~Session~ session
    }
    class UserRole {
        -String value
        -Set~User~ userSet
    }
    class Session {
        -String token
        -SessionState sessionState
        -User user
    }
    class SessionState {
        <<enumeration>>
        IN_ACTIVE
        ACTIVE
    }

    BaseModel <|-- User
    BaseModel <|-- UserRole
    BaseModel <|-- Session
    User "1" --> "*" Session
    User "*" --> "*" UserRole
    Session --> SessionState
```

### 6.3 Session lifecycle

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : successful JWT login
    ACTIVE --> IN_ACTIVE : token expired during validation
    ACTIVE --> IN_ACTIVE : email in token does not match user
    ACTIVE --> ACTIVE : token validated successfully
    IN_ACTIVE --> [*]
```

---

## 7. API Reference

Base URL: `http://localhost:${SERVER_PORT}`

### 7.1 Endpoint summary

| Method | Endpoint | Purpose | Success | Error |
|--------|----------|---------|---------|-------|
| `POST` | `/auth/signUp` | Register a new user | `200` + `UserDto` | `400` if the user already exists |
| `POST` | `/auth/loginByPassword` | Email and password login (no token) | `200` + `UserDto` | `500` (see note below) |
| `POST` | `/auth/loginByPasswordAndJWT` | Login and receive a JWT | `200` + `UserDto` + token header | `500` (see note below) |
| `POST` | `/auth/validateToken` | Validate a JWT and session | `200` `"Token is valid"` | `400` or `500` |
| `GET` | `/users/{id}` | Fetch a user by id | `200` + `UserDto` | `500` if not found |

> **Note:** Only `UserAlreadyExistsDuringSignUpException` is mapped to `400`. Every other exception currently falls through to the generic handler and returns `500` with the exception message. See [Known Issues](#13-known-issues-and-improvement-roadmap).

### 7.2 Request and response objects

**`SignUpRequestDto` / `LoginRequestDto`**
```json
{
  "email": "user@example.com",
  "password": "MyStrongPassword"
}
```

**`ValidateTokenRequestDto`**
```json
{
  "token": "<jwt>",
  "userId": 1
}
```

**`UserDto` (response)**
```json
{
  "email": "user@example.com",
  "userRoleSet": []
}
```

### 7.3 Examples

**Sign up**
```bash
curl -X POST http://localhost:8080/auth/signUp \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"MyStrongPassword"}'
```

**Login and get JWT**
```bash
curl -i -X POST http://localhost:8080/auth/loginByPasswordAndJWT \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"MyStrongPassword"}'
```
The JWT is returned in the `Set-Cookie` response header.

**Validate token**
```bash
curl -X POST http://localhost:8080/auth/validateToken \
  -H "Content-Type: application/json" \
  -d '{"token":"<jwt-from-login>","userId":1}'
```

**Get user**
```bash
curl http://localhost:8080/users/1
```

### 7.4 OAuth2 / OIDC endpoints (Spring Authorization Server)

These are exposed automatically by the authorization server configuration in `SecurityConfig`:

| Endpoint | Purpose |
|----------|---------|
| `/oauth2/authorize` | Authorization endpoint |
| `/oauth2/token` | Token endpoint |
| `/oauth2/jwks` | Public keys (JWK Set) |
| `/.well-known/openid-configuration` | OIDC discovery |
| `/userinfo` | OIDC user info |

---

## 8. Flow Diagrams

### 8.1 Sign-up sequence

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant AC as AuthController
    participant AS as AuthService
    participant UR as UserRepository
    participant K as KafkaProducerClient
    participant DB as MySQL
    participant T as Kafka (sendEmail)

    C->>AC: POST /auth/signUp {email, password}
    AC->>AS: signUp(email, password)
    AS->>UR: findByEmail(email)
    UR->>DB: SELECT
    DB-->>UR: result
    alt user already exists
        AS-->>AC: throw UserAlreadyExistsDuringSignUpException
        AC-->>C: 400 "User already present"
    else new user
        AS->>AS: BCrypt encode password
        AS->>K: sendMessage("sendEmail", EmailDto as JSON)
        K->>T: publish welcome email event
        AS->>UR: save(user)
        UR->>DB: INSERT
        AS-->>AC: User
        AC->>AC: convert User to UserDto
        AC-->>C: 200 UserDto
    end
```

### 8.2 Login with JWT sequence

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant AC as AuthController
    participant AS as AuthService
    participant UR as UserRepository
    participant SR as SessionRepository
    participant DB as MySQL

    C->>AC: POST /auth/loginByPasswordAndJWT {email, password}
    AC->>AS: loginByPasswordAndJWT(email, password)
    AS->>UR: findByEmail(email)
    UR->>DB: SELECT
    alt email not found
        AS-->>AC: throw UserNotExistDuringLoginException
        AC-->>C: error response
    else email found
        AS->>AS: BCrypt.matches(password, hash)
        alt password mismatch
            AS-->>AC: throw InvalidLoginPassword
            AC-->>C: error response
        else password OK
            AS->>AS: build claims (email, roles, iat, expiry = now + 10,000,000 ms)
            AS->>AS: sign JWT with HS256
            AS->>SR: save(Session{token, ACTIVE, user})
            SR->>DB: INSERT session
            AS-->>AC: (User, headers with token)
            AC-->>C: 200 UserDto + Set-Cookie: JWT
        end
    end
```

### 8.3 Token validation flowchart

```mermaid
flowchart TD
    A(["POST /auth/validateToken<br/>token + userId"]) --> B{"Active session exists for<br/>token + userId + ACTIVE?"}
    B -- No --> X1["Throw 'Invalid token'"]
    B -- Yes --> C["Parse JWT and verify signature"]
    C --> D{"expiry less than now?"}
    D -- Yes --> E["Set session = IN_ACTIVE<br/>save session"]
    E --> X2["Throw 'Token Expired: Please login again'"]
    D -- No --> F["Load user by userId"]
    F --> G{"email claim equals<br/>user email?"}
    G -- No --> H["Set session = IN_ACTIVE<br/>save session"]
    H --> X3["Throw 'Email not matched: Please login again'"]
    G -- Yes --> OK(["Return true<br/>200 'Token is valid'"])
```

### 8.4 End-to-end user journey

```mermaid
flowchart LR
    S1["1. Sign up"] --> S2["2. Welcome email event<br/>published to Kafka"]
    S1 --> S3["3. Login with email + password"]
    S3 --> S4["4. Receive JWT<br/>(session stored as ACTIVE)"]
    S4 --> S5["5. Call other services<br/>with the JWT"]
    S5 --> S6["6. Other service calls<br/>/auth/validateToken"]
    S6 --> S7{"Valid?"}
    S7 -- Yes --> S8["Request allowed"]
    S7 -- No --> S9["Reject / ask user to login again"]
```

---

## 9. Design Document

### 9.1 Goals

- Provide a single, reusable identity service for the e-commerce microservices.
- Keep credentials safe (BCrypt hashing, no plain-text storage).
- Support **stateful token validation**, so a token can be revoked by marking its session inactive.
- Decouple side effects (emails) from the sign-up request using an event stream.
- Be discoverable and horizontally scalable behind Eureka.

### 9.2 Non-goals (current version)

- Full RBAC enforcement on endpoints (roles are modelled but not yet enforced).
- Refresh tokens, logout, password reset and email verification.
- Multi-factor authentication.

### 9.3 Key design decisions

| # | Decision | Rationale | Trade-off |
|---|----------|-----------|-----------|
| 1 | **BCrypt** for password hashing | Adaptive, salted and industry standard | Slightly slower login (intentional) |
| 2 | **JWT plus DB session** (hybrid) | The JWT carries claims, while the session table gives server-side revocation | Each validation costs a DB lookup, so it is less stateless than a pure JWT |
| 3 | **Separate DTOs** from entities | The password hash is never serialised in API responses via `UserDto` | Extra mapping code (`Conversion`) |
| 4 | **Kafka** for the welcome email | Sign-up does not depend on the email provider being up | Needs a Kafka broker and a consumer service |
| 5 | **Eureka** registration | Other services look this one up by name instead of a hard-coded URL | Requires a running Eureka server |
| 6 | **`BaseModel`** mapped superclass | Common `id` handling in one place | None significant |
| 7 | **Many-to-many users and roles** | A user can hold several roles | Join table and extra queries |
| 8 | **Spring Authorization Server** included | Path to standards-based OAuth2 / OIDC | Currently configured as an in-memory demo |
| 9 | `ddl-auto=update` | Fast iteration in development | Not suitable for production (use Flyway or Liquibase) |

### 9.3.1 Why a session table in addition to JWT?

A pure JWT cannot be revoked before it expires. By storing each issued token as a `Session` row and checking for an `ACTIVE` session during validation, the service can:

- invalidate a token immediately (set it to `IN_ACTIVE`),
- support several concurrent sessions per user (laptop, mobile, tablet),
- audit which tokens were issued to which user.

### 9.4 JWT structure

| Claim | Description |
|-------|-------------|
| `email` | The user's email |
| `roles` | The user's roles |
| `iat` | Issued-at time in epoch milliseconds |
| `expiry` | Custom expiry claim in epoch milliseconds (`now + 10,000,000 ms`, about 2.8 hours) |

Signed with **HS256**.

### 9.5 Error handling strategy

| Exception | Raised when | Current HTTP status |
|-----------|-------------|---------------------|
| `UserAlreadyExistsDuringSignUpException` | Sign-up with an existing email | `400` |
| `UserNotExistDuringLoginException` | Login with an unknown email | `500` (generic handler) |
| `InvalidLoginPassword` | Wrong password | `500` (generic handler) |
| `RuntimeException` (token or user problems) | Invalid or expired token, user not found | `500` (generic handler) |

### 9.6 Security configuration overview

```mermaid
flowchart TB
    REQ["Incoming HTTP request"] --> F1

    subgraph F1["SecurityFilterChain @Order(1): Authorization Server"]
        direction TB
        A1["Handles OAuth2 / OIDC endpoints<br/>/oauth2/**, /.well-known/**, /userinfo"]
        A2["Redirect HTML requests to /login"]
        A3["JWT resource server for userinfo"]
    end

    F1 -->|"not an authorization-server endpoint"| F2

    subgraph F2["Default chain: permitAll"]
        B1["CORS disabled"]
        B2["CSRF disabled"]
        B3["All requests permitted"]
    end

    F2 --> CTRL["AuthController / UserController"]
```

### 9.7 Non-functional considerations

| Concern | Current state | Direction |
|---------|---------------|-----------|
| Scalability | Stateless service instances, with state in MySQL | Add a DB index on `session(token, user_id, session_state)` and a read cache |
| Availability | Eureka registration enables multiple instances | Add health checks and a circuit breaker for Kafka |
| Security | BCrypt hashing, JWT signing | See the [roadmap](#13-known-issues-and-improvement-roadmap) |
| Observability | SQL and Spring Security trace logging | Add Actuator, metrics and structured logs |
| Testability | Only a context-load test | Add unit tests (Mockito) and integration tests (Testcontainers) |

---

## 10. Configuration

`src/main/resources/application.properties`

| Property | Purpose | Default / Example |
|----------|---------|-------------------|
| `spring.application.name` | Service name registered in Eureka | `UserAuthenticationService` |
| `server.port` | HTTP port, read from the **`SERVER_PORT`** environment variable | **required**, e.g. `8080` |
| `spring.datasource.url` | MySQL JDBC URL | `jdbc:mysql://localhost:3306/ecommerce_user_service` |
| `spring.datasource.username` / `password` | DB credentials | set in the properties file (move to env vars) |
| `spring.jpa.hibernate.ddl-auto` | Schema management | `update` |
| `spring.jpa.show-sql`, `hibernate.format_sql` | SQL logging | `true` |
| `logging.level.org.springframework.security` | Security debug logging | `trace` |
| `eureka.client.service-url.defaultZone` | Eureka server URL | `http://localhost:8761/eureka/` |

**Kafka:** no `spring.kafka.*` properties are set, so Spring Boot defaults to a broker at `localhost:9092` with String serialisers. Add `spring.kafka.bootstrap-servers` for any other environment.

---

## 11. Getting Started

### 11.1 Prerequisites

- Java 17+
- Maven 3.8+ (or use the included `./mvnw`)
- MySQL 8 running on port 3306
- Kafka broker on `localhost:9092`
- Eureka server on `localhost:8761`

### 11.2 Set up the database

```sql
CREATE DATABASE ecommerce_user_service;
CREATE USER 'Ecommerce_clone'@'localhost' IDENTIFIED BY '<your-password>';
GRANT ALL PRIVILEGES ON ecommerce_user_service.* TO 'Ecommerce_clone'@'localhost';
FLUSH PRIVILEGES;
```

Update `spring.datasource.username` and `spring.datasource.password` to match. Tables are created automatically by Hibernate.

### 11.3 Run Kafka (optional but recommended)

Without a broker, the sign-up Kafka send may block or log errors while the producer tries to connect. Run Kafka locally, for example with Docker:

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
```

### 11.4 Build and run

```bash
# 1. Clone
git clone https://github.com/Manoj-RD-Singh/ECommerce_UserService.git
cd ECommerce_UserService

# 2. Set the port (required)
export SERVER_PORT=8080          # Windows PowerShell: $env:SERVER_PORT=8080

# 3. Run
./mvnw spring-boot:run

# or build a jar
./mvnw clean package
java -jar target/UserAuthenticationService-0.0.1-SNAPSHOT.jar
```

### 11.5 Run the tests

```bash
./mvnw test
```

---

## 12. Testing the APIs

A suggested manual test order:

1. `POST /auth/signUp` creates the user (`200`).
2. Repeat the same sign-up. Expect `400 User already present`.
3. `POST /auth/loginByPasswordAndJWT` returns `200` and a JWT in the `Set-Cookie` header.
4. `POST /auth/validateToken` with that token and the `userId`. Expect `200 Token is valid`.
5. Wait for the token to expire (or edit the session row in the DB). Validate again and expect a failure and the session set to `IN_ACTIVE`.
6. `GET /users/{id}` returns the user DTO.

---

## 13. Known Issues and Improvement Roadmap

These are observations from reading the current code. They are listed so the project can be hardened before real-world use. The first group is the most important.

### 13.1 Security (high priority)

| # | Observation | Suggested fix |
|---|-------------|---------------|
| 1 | The JWT signing secret and the DB credentials are written directly in source and properties files, so they end up in version control. | Load them from environment variables or a secrets manager, and rotate the ones already committed. |
| 2 | `POST /auth/loginByPassword` puts the user's **password hash** in a response header. | Remove those headers. Return only what the client needs. |
| 3 | The JWT is returned as the raw value of `Set-Cookie`, which is not a valid cookie format. | Return it in an `Authorization: Bearer` header, or build a proper `ResponseCookie` (`HttpOnly`, `Secure`, `SameSite`). |
| 4 | All endpoints are `permitAll`, and CSRF and CORS are disabled. | Protect `/users/**` with authentication and apply role checks. |
| 5 | The JWT uses a custom `expiry` claim instead of the standard `exp`, and the deprecated `signWith(SignatureAlgorithm, String)` call. | Use the standard `exp` claim and `signWith(SecretKey)` from JJWT 0.12. |
| 6 | Login responses differ for "unknown email" and "wrong password". | Return one generic "invalid credentials" message to avoid user enumeration. |

### 13.2 Correctness and design

| # | Observation | Suggested fix |
|---|-------------|---------------|
| 7 | `signUp` publishes the Kafka message **before** saving the user, so a failed save can still trigger a welcome email. The `to` and `from` addresses are also hard-coded. | Save first, then publish, using the new user's email. Consider the transactional outbox pattern. |
| 8 | Login and token errors return `500`. | Add handlers: unknown user or bad password to `401`, invalid or expired token to `401`, user not found to `404`. |
| 9 | `UserDto` exposes `UserRole`, which links back to `User`. This can cause recursive JSON or lazy-loading problems once roles exist. The same entity is also placed in the JWT claims. | Expose role names (`Set<String>`) in both the DTO and the JWT. |
| 10 | The `Session.token` column uses the default `VARCHAR(255)`. A JWT with several claims can be longer. | Use `@Column(length = 1000)` or `TEXT`, or store a hash of the token. |
| 11 | `SessionState` is stored with `EnumType.ORDINAL`, so reordering the enum silently corrupts data. | Use `EnumType.STRING`. |
| 12 | Two `SecurityFilterChain` beans with the same "permit all" rules exist (`SecurityConfig` and `SecuritySecurity`), and the OAuth2 login page is not wired up because form login is commented out. | Keep a single default chain and finish or remove the OAuth2 login setup. |
| 13 | The OAuth2 server uses an in-memory client and generates a new RSA key at each startup. | Persist clients (JDBC) and load keys from a keystore. |
| 14 | No input validation (`email` format, password strength, null checks). | Add `@Valid` with Jakarta Validation annotations on the request DTOs. |
| 15 | Sign-up never assigns a role, and there is no logout or session clean-up. | Assign a default role such as `CUSTOMER`, and add a logout endpoint and a scheduled clean-up of inactive sessions. |

### 13.3 Engineering hygiene

- Add unit tests (`AuthService` with Mockito) and integration tests (Testcontainers for MySQL and Kafka).
- Replace field injection (`@Autowired`) with constructor injection.
- Rename the `Repositories` package to lowercase `repositories` to follow Java conventions.
- Add Spring Boot Actuator, OpenAPI / Swagger documentation and a Dockerfile with `docker-compose` for MySQL, Kafka and Eureka.
- Replace `System.out.println` in `AuthService` with the SLF4J logger.
- Introduce database migrations (Flyway or Liquibase) instead of `ddl-auto=update`.

### 13.4 Suggested roadmap

```mermaid
timeline
    title Improvement Roadmap
    Phase 1 - Harden : Move secrets to env vars : Remove password hash header : Proper HTTP status codes : Input validation
    Phase 2 - Complete the feature set : Role assignment and RBAC : Logout and refresh tokens : Password reset : Email verification
    Phase 3 - Production readiness : Unit and integration tests : Dockerise with compose : Flyway migrations : Actuator and metrics
    Phase 4 - Standards based auth : Persistent OAuth2 clients : Keystore based signing keys : Social login
```

---

## 14. Author

**Manoj Singh** · [GitHub: Manoj-RD-Singh](https://github.com/Manoj-RD-Singh)

Part of the *E-Commerce Clone* microservices project.
