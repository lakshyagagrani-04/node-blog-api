# Blog API with CRUD & Pagination

## Project Overview

This project is a RESTful Blog API built using **Node.js**, **Express.js**, and **MongoDB Atlas**. It provides secure user authentication using JWT and supports complete CRUD operations for blog posts. Additional features include pagination, search functionality, and ownership-based authorization to ensure only the author of a post can update or delete it.

---

## Features

### Authentication

- User Registration
- User Login
- JWT Authentication
- Protected Routes
- Password Hashing using bcryptjs

### Blog Management

- Create Blog Post
- Get All Blog Posts
- Get Blog by ID
- Update Blog Post
- Delete Blog Post

### Additional Features

- Pagination
- Search by Title or Content
- Ownership Restriction (Only the creator can edit/delete)
- Input Validation
- Global Error Handling

---

## Technologies Used

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JSON Web Token (JWT)
- bcryptjs
- express-validator
- cookie-parser
- cors
- helmet
- express-rate-limit
- dotenv

---

## Project Structure

```
blog-project/
│
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── validators/
│   └── app.js
│
├── server.js
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
└── README.md
```

---

## Installation

Clone or extract the project.

Install dependencies:

```bash
npm install
```

---

## Environment Variables

Create a `.env` file in the project root using the values from `.env.example`.

Example:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

ACCESS_TOKEN_SECRET=your_access_token_secret

REFRESH_TOKEN_SECRET=your_refresh_token_secret
```

---

## Running the Project

Development mode:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

Server:

```
http://localhost:5000
```

---

## API Endpoints

### Authentication

#### Register User

**POST**

```
/api/auth/register
```

#### Login User

**POST**

```
/api/auth/login
```

#### Get User Profile

**GET**

```
/api/auth/profile
```

Authentication Required.

---

### Blog APIs

#### Create Blog

**POST**

```
/api/posts
```

Authentication Required.

---

#### Get All Blogs

**GET**

```
/api/posts
```

Supports:

```
?page=1&limit=5

?search=node
```

---

#### Get Blog by ID

**GET**

```
/api/posts/:id
```

---

#### Update Blog

**PUT**

```
/api/posts/:id
```

Authentication Required.

Only the author can update the blog.

---

#### Delete Blog

**DELETE**

```
/api/posts/:id
```

Authentication Required.

Only the author can delete the blog.

---

## Authentication Flow

1. Register a new user.
2. Login using email and password.
3. Receive a JWT Access Token.
4. Include the Access Token in the Authorization header:

```
Authorization: Bearer <your_access_token>
```

5. Access protected endpoints.
6. Create, update, or delete your own blog posts.

---

## Testing

The APIs were tested successfully using **Postman**.

---

## Author

**Kush Gagrani**

Backend Development Internship Assignment