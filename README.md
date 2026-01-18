# Task Management REST API (FastAPI)

A secure and scalable **Task Management REST API** built with **FastAPI**, featuring **JWT authentication**, **user management**, and **CRUD operations** for tasks. This project demonstrates clean backend architecture and is suitable for SaaS, startup, and enterprise use cases.

---

## 🚀 Features

* User registration and login
* JWT-based authentication
* Create, read, update, and delete tasks
* Task ownership per user
* SQLite database (easy to switch to PostgreSQL)
* Interactive API documentation (Swagger UI)
* Clean and modular project structure

---

## 🛠️ Tech Stack

* **Python 3.11**
* **FastAPI** – high-performance REST framework
* **SQLAlchemy** – ORM
* **SQLite** – database
* **JWT (python-jose)** – authentication
* **Passlib (bcrypt)** – password hashing
* **Uvicorn** – ASGI server

---

## 📂 Project Structure

```
task_api/
│
├── app/
│   ├── main.py        # Application entry point
│   ├── database.py    # Database configuration
│   ├── models.py      # SQLAlchemy models
│   ├── schemas.py     # Pydantic schemas
│   ├── auth.py        # Authentication & JWT logic
│   └── crud.py        # Database operations
│
├── venv/              # Virtual environment
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup & Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/asegithub2023/task-management-api.git
cd task-management-api
```

### 2️⃣ Create and activate virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python -m venv venv
source venv/bin/activate
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```
http://127.0.0.1:8000
```

Interactive documentation:

```
http://127.0.0.1:8000/docs
```

---

## 🔐 API Endpoints (Overview)

### Authentication

* `POST /signup` – Register a new user
* `POST /login` – Login and receive JWT token

### Tasks

* `POST /tasks` – Create a task
* `GET /tasks` – List user tasks
* `PUT /tasks/{id}` – Update task
* `DELETE /tasks/{id}` – Delete task

(All task routes are protected with JWT authentication.)

---

## 🧪 Example Use Case

* A user signs up and logs in
* Receives a JWT token
* Uses the token to manage personal tasks securely

---

## 📦 Save Dependencies

To freeze dependencies:

```bash
pip freeze > requirements.txt
```

---

## 📄 License

This project is open-source and available for educational purposes.

---

👨‍💻 **Author:** Asefa Negash
