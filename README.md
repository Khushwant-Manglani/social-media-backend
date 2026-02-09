# 📌 Social Media Question App – Spring Boot Backend

A RESTful backend application built with **Spring Boot** that supports **JWT-based authentication**, **refresh tokens**, and **social media–like features** such as posts, comments, likes, and user activity tracking.

---

## 🚀 Features

### 🔐 Authentication & Security

- User **registration & login**
- **JWT-based authentication**
- **Refresh token** mechanism
- Password encryption using **BCrypt**
- Stateless authentication
- Custom `UserDetailsService`

### 👤 User

- Create, update, delete users
- Fetch user profile (safe response, no password)
- Fetch **user activity** (recent likes & comments)
- Custom exception handling (`UserNotFoundException`)

### 📝 Posts

- Create, update, delete posts
- Fetch all posts
- Fetch posts by user
- Fetch post **with likes**
- Post creation timestamp

### 💬 Comments

- Create comments
- Fetch comments by:
  - user
  - post
  - both

- Safe comment response DTO

### ❤️ Likes

- Like / unlike posts
- Fetch recent likes for posts

---

## 🛠️ Tech Stack

- **Java 17**
- **Spring Boot**
- **Spring Security**
- **JWT (io.jsonwebtoken)**
- **JPA / Hibernate**
- **MySQL**
- **Lombok**

---

## 📂 Project Structure

```
com.example.questionapp
│
├── controllers        # REST Controllers
├── services           # Business logic
├── dataAccess         # JPA Repositories
├── entities           # Database entities
├── security           # JWT, filters, user details
├── requests           # Request DTOs
├── responses          # Response DTOs
├── exceptions         # Custom exceptions
```

---

## 🔑 Authentication Flow

1. User logs in with username & password
2. Server returns:
   - `accessToken` (JWT)
   - `refreshToken`

3. JWT is sent in headers:

   ```
   Authorization: Bearer <JWT_TOKEN>
   ```

4. When access token expires:
   - Client calls `/auth/refresh`
   - New access token is generated

---

## 🔁 JWT Details

- Algorithm: **HS512**
- Subject: **User ID**
- Expiry time: configurable
- Secret key stored in `application.properties`

---

## ⚙️ Configuration

### `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/question
spring.datasource.username=root
spring.datasource.password=your_password

question.app.secret=socialMedia
question.expires.in=350000
refresh.token.expires.in=700000
```

---

## 📡 API Endpoints (Main)

### Auth

- `POST /auth/login`
- `POST /auth/register`
- `POST /auth/refresh`

### User

- `GET /users/{id}`
- `PUT /users/{id}`
- `DELETE /users/{id}`
- `GET /users/activity/{id}`

### Post

- `GET /posts`
- `GET /posts/{id}`
- `POST /posts`
- `PUT /posts/{id}`
- `DELETE /posts/{id}`

### Comment

- `GET /comments`
- `POST /comments`

---

## 🧠 Design Highlights

- DTO usage to **hide sensitive fields**
- Separation of concerns (Controller → Service → Repository)
- Custom exception handling
- Optional-based filtering
- Native queries for optimized activity feeds
- Clean JWT + Refresh Token implementation

---
