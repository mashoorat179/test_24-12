📝 Task Manager Application
Django REST Framework + React + JWT Authentication
📌 Project Overview

This is a full-stack Task Manager (Todo) application built using Django REST Framework for the backend and React for the frontend.
The project implements JWT-based authentication using SimpleJWT, allowing users to register, log in, and manage their personal tasks securely.

Each user can:

Register an account

Log in using JWT authentication

Create, view, update, and delete their own tasks

Log out securely

Tasks are user-specific, meaning one user cannot access another user’s tasks.

🛠️ Tech Stack
Backend

Python

Django

Django REST Framework

SimpleJWT (JWT Authentication)

SQLite (Database)

django-cors-headers

Frontend

React

Axios

React Router DOM

🔐 Authentication Flow (JWT)

User logs in using username & password

Backend returns an access token

Token is stored in localStorage

Token is sent in the Authorization header for protected API requests

Backend validates the token and allows access

📁 Project Structure
task_manager/
│
├── backend/
│   ├── backend/
│   │   ├── settings.py
│   │   ├── urls.py
│   │
│   ├── accounts/
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │
│   ├── todos/
│   │   ├── models.py
│   │   ├── serializers.py
│   │   ├── views.py
│   │   ├── urls.py
│   │
│   └── manage.py
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.js
│   │   │   ├── TodoPage.js
│   │   │
│   │   ├── App.js
│   │
│   └── package.json
│
└── README.md

⚙️ Backend Setup (Django)
1️⃣ Create Virtual Environment
python -m venv venv
venv\Scripts\activate

2️⃣ Install Dependencies
pip install django djangorestframework djangorestframework-simplejwt django-cors-headers

3️⃣ Run Migrations
python manage.py makemigrations
python manage.py migrate

4️⃣ Start Backend Server
python manage.py runserver


Backend runs at:

http://127.0.0.1:8000/

⚙️ Frontend Setup (React)
1️⃣ Install Dependencies
npm install

2️⃣ Start React Server
npm start


Frontend runs at:

http://localhost:3000/

🔗 API Endpoints
🔐 Authentication
Method	Endpoint	Description
POST	/api/accounts/register/	Register a new user
POST	/api/accounts/login/	Login & get JWT token
✅ Tasks
Method	Endpoint	Description
GET	/api/tasks/	Get logged-in user's tasks
POST	/api/tasks/	Create a new task
PUT	/api/tasks/<id>/	Update a task
DELETE	/api/tasks/<id>/	Delete a task

All task endpoints require JWT authentication.

🔒 Security Features

JWT Authentication

Protected routes in React

User-specific task access

Unauthorized users cannot access tasks

👋 User Greeting Feature

Username is embedded inside the JWT token

Token is decoded on the frontend

Displays:
“👋 Hello, <username>!”

🚀 Features Summary

✔ User Registration
✔ User Login
✔ JWT Authentication
✔ Protected Routes
✔ Create Tasks
✔ View Tasks
✔ Logout
✔ User-based Authorization

📌 Future Improvements

Refresh token handling

Task editing UI

Task completion toggle

Better UI styling

Token expiration handling

👨‍💻 Author

Mashoor
Full Stack Django + React Project