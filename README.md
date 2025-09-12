# 🛡️ Spring Security JWT-Based REST API

This project is a sample RESTful API service built with **Spring Boot** and **Spring Security**. It's designed to demonstrate **JWT-based authentication**, **role-based authorization**, and best practices for securing a modern web application against common vulnerabilities.

---

## 🚀 Features

### Core Security & Authentication

* **JWT Authentication**: A stateless security model using **JSON Web Tokens**.
* **Authentication Endpoints**:
   - [x] * `POST /api/auth/register`: Register new users. 
   - [x] * `POST /api/auth/login`: Authenticate and receive a JWT.
   - [x] * `POST /api/auth/refresh`: Refresh an expired access token using a refresh token.
* **Authorization**:
   - [x] * **Role-Based Access Control (RBAC)**: Define and enforce roles, including `ROLE_USER` and `ROLE_ADMIN`.
   - [] * **Method-Level Security**: Use `@PreAuthorize` to secure individual methods with fine-grained control.
* **Secure API Access**: All endpoints (except public authentication routes) require a valid JWT.

### Security Best Practices

- [x] * **Password Hashing**: Passwords are securely stored using **BCrypt** hashing.
- [ ] * **Secure JWT Handling**:
    * Utilizes a **refresh token** and **access token** pair to enhance security.
    * Implements token expiration and blacklisting/invalidation.
- [ ] * **Vulnerability Protection**:
    * **SQL Injection**: Prevented by using **JPA/Hibernate** with prepared statements.
    * **XSS**: Inputs are sanitized, and secure response headers are configured.
    * **CSRF Protection**: Enabled where applicable.
- [ ] * **Secure Headers**: Configures security headers to mitigate common attacks:
    * `X-Content-Type-Options: nosniff`
    * `X-Frame-Options: DENY`
    * `Content-Security-Policy`
    * `Strict-Transport-Security` (HSTS)
- [ ] * **HTTPS Only**: Enforces secure communication via SSL/TLS.
- [ ] * **Rate Limiting**: Protects login endpoints against brute-force attacks.
- [] * **Data Masking**: Prevents sensitive information (passwords, tokens) from being logged.

---

## 📝 API Endpoints

| Method | Endpoint | Description | Roles Required |
|:---|:---|:---|:---|
| `POST` | `/api/auth/register` | Register a new user. | `None` (Public) |
| `POST` | `/api/auth/login` | Authenticate and get a JWT. | `None` (Public) |
| `POST` | `/api/auth/refresh` | Get a new access token using a valid refresh token. | `None` (Public) |
| `GET` | `/api/users/me` | Get the current user's profile. | `ROLE_USER`, `ROLE_ADMIN` |
| `GET` | `/api/admin/users` | List all registered users. | `ROLE_ADMIN` |



---

## 🛠️ Tech Stack

* **Backend**: **Spring Boot**
* **Security**: **Spring Security**
* **Database**: **Spring Data JPA** with **PostgreSQL**
* **JWT**: **jjwt** library for token management
- [ ] * **API Docs**: **Swagger/OpenAPI**
- [ ] * **Testing**: **JUnit** and **Mockito** 
