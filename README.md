🧑‍💼 Employee Management System

(Full Stack Project – BucketStudy Internship Submission)

📌 Project Overview

The Employee Management System is a full-stack web application developed as part of the BucketStudy Full Stack Development Internship.

This project allows:

Admins to manage employees (Add, View, Delete)

Employees to securely log in and view their personal profile

Role-based authentication & authorization using JWT

The system is fully deployed with:

Backend on Render

Database on MongoDB Atlas

Frontend on Netlify

🌐 Live Deployment Links

Frontend (Netlify):
👉 https://employemanagmentfinalfrontend.netlify.app

Backend API (Render):
👉 https://employee-managment-system-backend-8.onrender.com

🛠️ Tech Stack
🔹 Backend

Node.js

Express.js

MongoDB (Mongoose)

JSON Web Token (JWT)

bcryptjs

🔹 Frontend

React.js

React Router DOM

React Hooks

Fetch API

CSS

🔹 Tools

VS Code

Thunder Client (API Testing)

Git & GitHub

Netlify (Frontend Hosting)

Render (Backend Hosting)

📂 Project Structure
BS1765869829324_Employee_Management_System_final/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── screenshots/
│   ├── server.js
│   ├── package.json
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── AdminDashboard.jsx
│   │   │   └── EmployeeDashboard.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── screenshots/
│   ├── package.json
│   └── README.md
│
└── README.md

🔐 Authentication & Authorization

Secure JWT-based authentication

Role-based access control:

Admin → Employee management

Employee → Profile view only

Protected routes implemented on frontend & backend

👤 Test Login Credentials (IMPORTANT)
🔑 Admin Login
Email: admin5@gmail.com
Password: admin123
🔑 Employee Login
makefile
Copy code
Email: employee1@gmail.com
Password: employee123
⚠️ Use these credentials for evaluation and testing

👨‍💼 Admin Features
Secure Admin Login

View all employees

Add new employees

Delete employees

Protected admin routes (only admins allowed)

👩‍💻 Employee Features
Secure Employee Login

View personal profile details

Restricted from admin operations

Protected employee routes

🔌 Backend API Endpoints
Authentication
POST /api/auth/register

POST /api/auth/login

Employee Management (JWT Required)
POST /api/employees – Add employee

GET /api/employees – Get all employees

PUT /api/employees/:id – Update employee

DELETE /api/employees/:id – Delete employee

📸 Screenshots
Backend (Thunder Client)
User Registration

User Login (JWT Token)

Add Employee

Get All Employees

Update Employee

Delete Employee

📁 Available in backend/screenshots/

Frontend UI
Login Page

Admin Dashboard

Add Employee Form

Employee Dashboard (Profile View)

📁 Available in frontend/screenshots/

▶️ How to Run Locally
🔹 Backend
bash
Copy code
cd backend
npm install
npm run dev
Create .env file:

ini
Copy code
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
🔹 Frontend
bash
Copy code
cd frontend
npm install
npm run dev
Open:

arduino
Copy code
http://localhost:5173
🧪 Testing
All backend APIs tested using Thunder Client

Frontend tested with role-based logins

Error handling implemented for unauthorized access

✅ Internship Task Completion Status
✔ User Authentication
✔ JWT Authorization
✔ Employee CRUD Operations
✔ Role-Based Access Control
✔ Backend API Testing
✔ Frontend–Backend Integration
✔ Cloud Deployment
✔ Screenshots Added
✔ Ready for Final Submission

👤 Author
Name: Hariharan
Internship: BucketStudy – Full Stack Development
