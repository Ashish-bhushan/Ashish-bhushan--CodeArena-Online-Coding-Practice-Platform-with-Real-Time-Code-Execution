# 🧠 Online Coding Platform – LeetCode-Like System

An Online Coding Platform inspired by **LeetCode / HackerRank**, where users can practice DSA problems, submit code in multiple languages, and receive real-time execution results in a secure, scalable environment.

This project demonstrates **backend engineering, system design, authentication, code execution security, and performance optimization**.

---

## 🚀 Project Overview

The platform allows users to solve Data Structures & Algorithms problems with real-time code execution and accurate verdicts. It supports multiple programming languages, secure authentication, admin-controlled problem management, and performance optimization using Redis caching.

### Key Objectives

* Real-time code execution
* Secure & isolated execution environment
* Admin-controlled problem lifecycle
* Scalable backend architecture

---

## 👥 User Roles

### 👤 Normal User

* Register and login securely
* Browse and solve DSA problems
* Submit code in multiple languages
* Receive Accepted / Rejected verdicts
* Track solved problem history

### 👨‍💼 Admin User

* Create, update, delete problems
* Add public & hidden test cases
* Manage users
* Validate submissions
* Full control over platform data

🔐 Role-Based Access Control (RBAC) is implemented using JWT.

---

## 🎨 Frontend Architecture

### Technologies Used

* React.js (component-based UI)
* HTML, CSS, JavaScript
* Responsive design (mobile & desktop)

### Frontend Features

* User dashboard (problem list, status)
* Code editor with language selection
* Submission result page
* Admin dashboard (problem CRUD operations)

The frontend communicates with the backend through **REST APIs**.

---

## ⚙️ Backend Architecture

### Technologies

* Node.js
* Express.js
* MongoDB
* JWT Authentication
* Redis (Caching)
* Judge0 API

The backend handles authentication, authorization, problem management, code execution, and performance optimization.

---

## 🔐 Authentication System

### Authentication Flow

1️⃣ **Register**

* User submits email & password
* Password hashed using bcrypt
* Verification email sent

2️⃣ **Email Verification**

* User clicks verification link
* Account becomes active

3️⃣ **Login**

* JWT token generated
* Token stored securely

4️⃣ **Logout**

* JWT token invalidated

5️⃣ **Forgot Password**

* Secure reset link sent via email

6️⃣ **Reset Password**

* Token verified
* New password hashed & saved

This flow mirrors real-world production authentication systems.

---

## 🗄️ Database Design

### 📦 USER Schema

| Field          | Purpose                   |
| -------------- | ------------------------- |
| firstName      | User personal info        |
| lastName       | User personal info        |
| email          | Unique identity (indexed) |
| password       | Encrypted password        |
| role           | user / admin              |
| solvedProblems | Track solved problems     |
| image          | Profile image             |

---

### 📦 PROBLEM Schema

| Field           | Purpose                   |
| --------------- | ------------------------- |
| title           | Problem title             |
| problemID       | Unique identifier         |
| testCases       | Public test cases         |
| hiddenTestCases | Validation cases          |
| initialCode     | Starter code per language |
| realSolution    | Admin reference solution  |
| runOutput       | Sample output             |
| hiddenOutput    | Final validation output   |

Hidden test cases prevent hard-coded solutions.

---

### 📦 SUBMISSION Schema

| Field         | Purpose              |
| ------------- | -------------------- |
| userSolution  | Submitted code       |
| problemID     | Problem reference    |
| verdict       | Accepted / Rejected  |
| language      | Programming language |
| executionTime | Performance metric   |

---

## ⚙️ Code Execution System (Core Feature)

### Execution Flow

1️⃣ User submits code
2️⃣ Backend sends code to Judge0 API
3️⃣ Code runs inside Docker-isolated container
4️⃣ Output compared with hidden test cases
5️⃣ Verdict returned to user

Docker ensures **sandboxed execution**, preventing malicious code and protecting the server.

---

## 🚀 Redis Caching (Performance Optimization)

### Why Redis?

* Avoid repeated execution of identical submissions
* Cache frequent problem data
* Reduce backend load

### Result

* Faster response time
* Improved scalability
* Optimized system performance

---

## 🛠️ Admin Features

* Create and manage problems
* Add public & hidden test cases
* Edit or delete problems
* Validate submissions
* Control platform content

The admin panel makes the system **production-ready**.

---

## 🔐 Security Measures

* Password hashing using bcrypt
* JWT authentication
* Role-based authorization
* Docker sandboxing
* Hidden test cases
* Input validation & sanitization
* Secure REST APIs

---

## 🧠 Real-World Industry Value

This project reflects real-world platforms like **LeetCode** and **HackerRank**, focusing on scalability, security, performance, and clean backend architecture.

---

## 📚 Key Learnings

* System design & backend architecture
* Secure authentication workflows
* Database modeling & indexing
* API optimization
* Real-time & isolated code execution
* Performance tuning with Redis

---

## 🎯 Why This Project?

This project combines **DSA, backend engineering, security, and real-time systems**, which are core skills required for modern software engineering roles.

---

## 🏁 One-Line Closing

Through this project, I learned system design, backend security, database modeling, API optimization, and scalable architecture.

---

## 👨‍💻 Author

**Ashish Bhushan Singh**
