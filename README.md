# 🛠 Task Manager Backend (MERN Stack)

Backend service for the **MERN Stack Task Manager** application.  
Built using **Node.js, Express.js, and MongoDB**, this backend provides secure authentication, task management APIs, and role-based access control.

---

## 📖 Overview
This backend handles:
- User authentication & authorization
- Task creation, assignment, and tracking
- Automated task status updates
- Secure API communication using JWT
- MongoDB-based persistent storage

It exposes RESTful APIs consumed by the React frontend.

---

## 🚀 Features
- 🔐 JWT-based Authentication
- 👥 User & Admin Roles
- 📝 Task CRUD Operations
- ⚡ Auto Task Status Updates
- 📌 Priority-based Task Handling
- 📎 File Attachment Support
- 📊 Task Report APIs
- 🗄 MongoDB Atlas Integration

---

## 🛠 Tech Stack
- **Node.js**
- **Express.js**
- **MongoDB (Mongoose)**
- **JWT (Authentication)**
- **Multer (File Uploads)**
- **dotenv**

---


---

## ⚙️ Installation & Setup

### 1️⃣ Install Dependencies
```bash
cd backend
npm install
```
###2️⃣ Environment Variables

Create a .env file in backend/:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=8000
ADMIN_INVITE_TOKEN=your_admin_invite_code

###3️⃣ Run Server
```npm run dev```


Server runs on:

```http://localhost:8000```

##🔐 Authentication

Uses JWT tokens

Token must be sent in headers:

```Authorization: Bearer <token>```

## 📡 API Documentation

Base URL:http://localhost:8000/

All protected routes require the following header:
Authorization: Bearer <JWT_TOKEN>


---

## 🔐 Authentication APIs

### ➤ Register User
**POST** `/auth/signup`

**Request Body**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```
Success Response
```{
  "message": "User registered successfully"
}```
```
➤ Login User

POST /auth/login

Request Body
```
{
  "email": "john@example.com",
  "password": "password123"
}
```

Success Response
```
{
  "token": "jwt_token_here",
  "user": {
    "_id": "user_id",
    "name": "John Doe",
    "email": "john@example.com"
  }
}
```
➤ Get Logged-in User

GET /auth/user

Headers
```
Authorization: Bearer <JWT_TOKEN>
```

Success Response
```
{
  "_id": "user_id",
  "name": "John Doe",
  "email": "john@example.com"
}
```
📝 Task APIs
➤ Get All Tasks

GET /tasks

Success Response
```
[
  {
    "_id": "task_id",
    "title": "Complete MERN Project",
    "description": "Finish backend APIs",
    "priority": "High",
    "status": "In Progress",
    "dueDate": "2026-01-20",
    "assignedTo": ["userId1", "userId2"]
  }
]
```
➤ Create Task

POST /tasks

Request Body
```
{
  "title": "Complete MERN Project",
  "description": "Finish backend APIs",
  "priority": "High",
  "dueDate": "2026-01-20",
  "assignedTo": ["userId1"]
}
```

Success Response
```
{
  "message": "Task created successfully"
}
```
➤ Update Task

PUT /tasks/:id

Request Body
```
{
  "status": "Completed"
}
```

Success Response
```
{
  "message": "Task updated successfully"
}
```
➤ Delete Task

DELETE /tasks/:id

Success Response
```
{
  "message": "Task deleted successfully"
}
```
📌 Task Status Values
```
Pending
```
```
In Progress
```
```
Completed
```

🛡 Error Response Format
```
{
  "error": "Unauthorized access"
}
```



