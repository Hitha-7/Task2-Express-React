# Task2-Express-React
# Task 2: Express + Postgres Backend & React Frontend

## Project Overview
This project is a **full-stack web application** that allows users to **Sign Up, Sign In, and view their profile**.  
- Backend: **Express.js + PostgreSQL + JWT**  
- Frontend: **React.js**  
- Features **user authentication** with protected routes.

---

## Tech Stack
- **Backend:** Node.js, Express, PostgreSQL, JWT, bcrypt  
- **Frontend:** React, React Router DOM, Fetch API  
- **Tools:** Postman, VS Code  

---

## Setup Instructions

### **Backend**
1. Navigate to the backend folder:
```bash
cd backend
Install dependencies:
npm install

Create .env file based on .env.example:
PORT=4000
DB_HOST=your_db_host
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=your_db_name
DB_PORT=5432
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=1d

npm run dev


### **Frontend**
npm install

Create .env file based on .env.example:
REACT_APP_API_BASE=http://localhost:4000/api
npm start

API routes:
| Method | Route            | Description                     | Protected |
| ------ | ---------------- | ------------------------------- | --------- |
| POST   | /api/auth/signup | Register a new user             | No        |
| POST   | /api/auth/signin | User login                      | No        |
| GET    | /api/users/me    | Get current logged-in user info | Yes       |

ScreenShots: "C:\Users\Dell\OneDrive\Task2\SS Day2Task"

Author

Hitha Shree
