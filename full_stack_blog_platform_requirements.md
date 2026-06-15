# Beginner Web Development Project Requirement
## Project Title: Full-Stack Blog Platform

## 1. Project Overview

Build a **full-stack blog platform** where users can register, log in, create blog posts, save drafts, publish posts, comment on posts, and manage their profile.

The goal of this project is to understand how a modern web application works using:

- React for frontend
- Express.js for backend APIs
- PostgreSQL for structured relational data
- MongoDB for flexible document-based data
- Redis for caching and performance improvement
- Docker for containerized development and deployment

---

## 2. Required Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Express.js | Backend REST API |
| PostgreSQL | Store users, published posts, comments, categories |
| MongoDB | Store drafts, activity logs, and flexible metadata |
| Redis | Cache frequently accessed data |
| Docker | Containerize frontend, backend, databases, and Redis |

---

## 3. Core Features

### A. User Management

The application should allow users to create and manage their accounts.

#### Required Features

- User registration
- User login
- User logout
- View user profile
- Edit user profile
- Role-based access for normal users and admins

#### Technology Usage

| Feature | Technology |
|---|---|
| Registration and login APIs | Express.js |
| User data storage | PostgreSQL |
| Password hashing | bcrypt |
| Authentication | JWT |
| Frontend forms | React |
| Token storage | Local storage or HTTP-only cookies |

#### PostgreSQL Users Table

```text
users
- id
- name
- email
- password_hash
- role
- created_at
- updated_at
```

---

### B. Blog Post Management

Users should be able to create, view, edit, delete, save, and publish blog posts.

#### Required Features

- Create a blog post
- View all published blog posts
- View a single blog post
- Edit a blog post
- Delete a blog post
- Save post as draft
- Publish draft as blog post

#### Technology Usage

| Feature | Technology |
|---|---|
| Blog APIs | Express.js |
| Published blog storage | PostgreSQL |
| Draft blog storage | MongoDB |
| Blog listing UI | React |
| Blog editor UI | React |

#### PostgreSQL Posts Table

```text
posts
- id
- user_id
- title
- slug
- summary
- content
- status
- created_at
- updated_at
```

#### MongoDB Draft Collection

```json
{
  "userId": "123",
  "title": "My First Blog",
  "content": "Draft content here",
  "tags": ["react", "node"],
  "lastEditedAt": "date"
}
```

---

### C. Comments System

Users should be able to comment on published blog posts.

#### Required Features

- Add comment on a blog post
- View comments for a blog post
- Delete own comment
- Admin can delete any comment

#### Technology Usage

| Feature | Technology |
|---|---|
| Comment APIs | Express.js |
| Comment storage | PostgreSQL |
| Comment UI | React |

#### PostgreSQL Comments Table

```text
comments
- id
- post_id
- user_id
- comment_text
- created_at
```

---

### D. Categories and Tags

The blog platform should support categories and tags for better organization.

#### Required Features

- Add category to a blog post
- Add multiple tags to a blog post
- Filter posts by category
- Filter posts by tag

#### Technology Usage

| Feature | Technology |
|---|---|
| Categories | PostgreSQL |
| Tags | PostgreSQL or MongoDB |
| Filtering APIs | Express.js |
| Filter UI | React |

---

## 4. Redis Caching Requirements

Redis should be used to improve performance for frequently accessed data.

### Required Caching

| Data | Redis Required |
|---|---|
| Homepage blog list | Yes |
| Single popular blog post | Yes |
| Categories list | Yes |
| Tags list | Optional |

### Expected Flow

When a user opens the homepage:

1. Backend checks Redis for cached blog posts.
2. If data exists in Redis, return the cached data.
3. If data does not exist, fetch blog posts from PostgreSQL.
4. Store the fetched result in Redis.
5. Return the response to the frontend.

### Example Redis Cache Keys

```text
posts:homepage
post:id:15
categories:list
tags:list
```

### Cache Expiry Rules

```text
Homepage posts: 5 minutes
Single post: 10 minutes
Categories: 30 minutes
Tags: 30 minutes
```

---

## 5. MongoDB Requirements

MongoDB should be used for data that is flexible and document-based.

### Use MongoDB For

- Blog drafts
- User activity logs
- Flexible post metadata
- Optional editor autosave history

### Activity Log Examples

Track actions such as:

- User logged in
- User created a post
- User updated a post
- User deleted a post
- User published a draft
- User updated profile

### MongoDB Activity Log Collection

```json
{
  "userId": "123",
  "action": "POST_CREATED",
  "details": {
    "postId": 12,
    "title": "My First Blog"
  },
  "createdAt": "date"
}
```

---

## 6. Frontend Requirements Using React

The frontend should be simple, clean, and easy to use.

### Required Pages

- Login page
- Register page
- Home page with blog list
- Single blog detail page
- Create blog page
- Edit blog page
- My drafts page
- User profile page
- Admin dashboard page

### React Requirements

The frontend should use:

```text
React Router
Axios or Fetch API
React Hooks
Reusable components
Basic form validation
Protected routes
```

### Suggested React Components

```text
Navbar
BlogCard
BlogList
BlogEditor
CommentBox
LoginForm
RegisterForm
ProfileCard
CategoryFilter
TagFilter
DraftList
AdminDashboard
```

---

## 7. Backend Requirements Using Express.js

The backend should expose REST APIs for all major features.

### Required API Modules

```text
/auth
/users
/posts
/comments
/categories
/tags
/drafts
/activity-logs
```

---

## 8. Required API Endpoints

### Auth APIs

```text
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
```

### User APIs

```text
GET /api/users/profile
PUT /api/users/profile
```

### Post APIs

```text
GET /api/posts
GET /api/posts/:id
POST /api/posts
PUT /api/posts/:id
DELETE /api/posts/:id
```

### Draft APIs

```text
GET /api/drafts
POST /api/drafts
PUT /api/drafts/:id
DELETE /api/drafts/:id
POST /api/drafts/:id/publish
```

### Comment APIs

```text
GET /api/posts/:id/comments
POST /api/posts/:id/comments
DELETE /api/comments/:id
```

### Category APIs

```text
GET /api/categories
POST /api/categories
PUT /api/categories/:id
DELETE /api/categories/:id
```

### Tag APIs

```text
GET /api/tags
POST /api/tags
```

---

## 9. Authentication and Authorization Requirements

### Required Rules

- Passwords must be hashed before storing.
- JWT should be used for authentication.
- Only logged-in users can create posts.
- Users can edit and delete only their own posts.
- Users can delete only their own comments.
- Admin can delete any post or comment.
- Admin can manage categories and tags.

### Roles

```text
user
admin
```

---

## 10. Database Usage Requirement

### PostgreSQL Should Store

- Users
- Published posts
- Comments
- Categories
- Tags
- User roles

### MongoDB Should Store

- Draft posts
- Activity logs
- Autosave content
- Flexible metadata

### Redis Should Store

- Cached homepage post list
- Cached single post details
- Cached categories list
- Cached tags list
- Optional rate-limiting data

---

## 11. Docker Requirements

The complete application should run using Docker.

### Required Containers

```text
frontend - React application
backend - Express.js application
postgres - PostgreSQL database
mongo - MongoDB database
redis - Redis cache
```

### Required Files

```text
frontend/Dockerfile
backend/Dockerfile
docker-compose.yml
.env.example
README.md
```

### Docker Compose Services

```text
react-frontend
express-backend
postgres-db
mongo-db
redis-cache
```

The complete project should run with:

```bash
docker compose up --build
```

---

## 12. Validation and Error Handling

The application should include basic validation and proper error handling.

### Required Validation

- Name is required during registration
- Email format should be valid
- Password should have minimum length
- Blog title is required
- Blog content is required
- Comment text is required
- Duplicate email should not be allowed

### Required Error Handling

- Invalid login credentials
- Unauthorized access
- Post not found
- Draft not found
- Comment not found
- Server error
- Database connection error

---

## 13. Suggested Folder Structure

```text
blog-platform/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── routes/
│   │   └── App.jsx
│   └── Dockerfile
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── middlewares/
│   │   ├── config/
│   │   ├── services/
│   │   └── server.js
│   └── Dockerfile
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 14. Deliverables

The final submission should include:

- Complete source code
- Dockerized setup
- README file with setup instructions
- API documentation
- Database schema
- Screenshots of the application
- Explanation of PostgreSQL usage
- Explanation of MongoDB usage
- Explanation of Redis caching
- Docker Compose setup

---

## 15. README Requirements

The README file should contain:

```text
Project overview
Tech stack used
Features implemented
Folder structure
Environment variables
Docker setup instructions
API documentation
Database schema explanation
Redis caching explanation
MongoDB usage explanation
Screenshots
```

---

## 16. Evaluation Criteria

| Area | Expected Outcome |
|---|---|
| React | Clean UI, routing, forms, reusable components |
| Express.js | Proper REST APIs and middleware |
| PostgreSQL | Correct relational schema and queries |
| MongoDB | Proper use for drafts and logs |
| Redis | Correct caching implementation |
| Docker | Application runs with one command |
| Authentication | JWT, password hashing, protected routes |
| Authorization | User and admin role handling |
| Error Handling | Proper validation and error responses |
| Documentation | Clear README and API documentation |
| Code Quality | Clean folder structure and readable code |

---

## 17. Optional Advanced Features

These features are optional and can be added after completing the core requirements.

- Blog cover image upload
- Search blog posts by keyword
- Like or bookmark posts
- Pagination on blog list
- Rich text editor
- Admin analytics dashboard
- Rate limiting using Redis
- Email verification
- Forgot password flow
- Blog view count tracking
- Featured posts section

---

## 18. Final Requirement Summary

Build a **Dockerized full-stack blog platform** using:

```text
React + Express.js + PostgreSQL + MongoDB + Redis + Docker
```

The platform must include:

```text
Authentication
User profiles
Blog CRUD
Draft management
Comments
Categories
Tags
Redis caching
MongoDB activity logs
Docker Compose setup
Clear documentation
```

The project should demonstrate how frontend, backend, databases, caching, authentication, and containerization work together in a real-world web application.
