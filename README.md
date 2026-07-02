# 🚗 Connected Car Fleet Management System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/Next.js-Framework-000000?style=for-the-badge&logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
</p>

<p align="center">
A full-stack, containerized fleet management platform that enables real-time monitoring, trip management, vehicle analytics, and operational insights for connected vehicles using FastAPI, React/Next.js, MongoDB Atlas, Redis, and Docker Compose.
</p>

---

# ✨ Project Overview

The **Connected Car Fleet Management System** is built using a modern microservices architecture to efficiently manage connected vehicles. It provides real-time monitoring, historical trip analysis, vehicle management, and interactive dashboards while leveraging Docker Compose for seamless deployment.

| Component            | Technology           | Role                                                        |
| :------------------- | :------------------- | :---------------------------------------------------------- |
| **Backend API**      | **FastAPI (Python)** | REST APIs, business logic, vehicle telemetry processing     |
| **Frontend**         | **React / Next.js**  | Fleet dashboard, analytics, and management interface        |
| **Database**         | **MongoDB Atlas**    | Stores vehicle information, trips, telemetry, and user data |
| **Cache Layer**      | **Redis**            | High-speed caching and session management                   |
| **Containerization** | **Docker Compose**   | Builds and orchestrates all application services            |

---

# 🚀 Getting Started

Follow these steps to run the complete application locally.

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/raveena31/Connected-Car-Fleet-Management-System.git

cd Connected-Car-Fleet-Management-System
```

---

## 2️⃣ Configure Environment Variables

Create a `.env` file in the project root.

```env
MONGO_URI=mongodb+srv://<YOUR_MONGODB_URI>

REDIS_HOST=redis_cache
REDIS_PORT=6379
```

---

## 3️⃣ Build & Start the Application

Run the following command:

```bash
docker compose up --build -d
```

This command will:

* Build the FastAPI backend image
* Build the React/Next.js frontend image
* Start the Redis cache
* Connect all services through Docker Compose
* Launch the application

---

## 4️⃣ Access the Application

| Service               | URL                                        |
| :-------------------- | :----------------------------------------- |
| 🚗 Fleet Dashboard    | http://localhost:3000                      |
| 📘 FastAPI Swagger UI | http://localhost:8000/docs                 |
| ⚡ Redis Cache         | redis_cache:6379 (internal Docker network) |

---

## 5️⃣ Verify Running Services

Check running containers:

```bash
docker compose ps
```

View live logs:

```bash
docker compose logs -f
```

Expected output:

* ✅ FastAPI connected to MongoDB Atlas
* ✅ Redis cache initialized
* ✅ Frontend running on port **3000**
* ✅ Backend available on port **8000**

---

## 6️⃣ Stop the Application

Stop all containers:

```bash
docker compose down
```

Remove containers and images:

```bash
docker compose down --rmi all
```

---

# 📂 Repository Structure

```text
Connected-Car-Fleet-Management-System/
│
├── backend/
│   ├── app/
│   ├── models/
│   ├── routes/
│   ├── requirements.txt
│   └── Dockerfile.backend
│
├── frontend/
│   ├── components/
│   ├── pages/
│   ├── public/
│   ├── package.json
│   └── Dockerfile.frontend
│
├── docker-compose.yml
├── .env
├── .gitignore
├── .dockerignore
└── README.md
```

---

# 🛠️ Tech Stack

| Category          | Technologies           |
| :---------------- | :--------------------- |
| Backend           | FastAPI, Python        |
| Frontend          | React, Next.js         |
| Database          | MongoDB Atlas          |
| Cache             | Redis                  |
| Containerization  | Docker, Docker Compose |
| API Documentation | Swagger UI             |
| Version Control   | Git & GitHub           |

---

# ⭐ Key Features

* 🚗 Real-time fleet monitoring
* 📍 Vehicle telemetry management
* 🛣️ Historical trip tracking
* 📊 Interactive analytics dashboard
* ⚡ Redis-powered caching
* ☁️ MongoDB Atlas cloud database
* 🐳 Fully containerized deployment using Docker Compose
* 📘 Automatic API documentation with Swagger UI
* 🔄 Scalable microservices architecture

---

# 📄 License

This project is intended for educational and research purposes.
