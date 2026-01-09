# Docker Containerization Assignment

**Class 13 – January 04**

This repository contains two simple containerized projects created using Docker:

- Next.js Application
- FastAPI Application

Both projects are Dockerized using Dockerfiles and run successfully using Docker Desktop.

---

## 📦 Projects Included

### 1. Next.js Docker App
- Framework: Next.js
- Runtime: Node.js
- Port: `3000`
- Docker Image: `nextjs-docker`

### 2. FastAPI Docker App
- Framework: FastAPI
- Runtime: Python
- Server: Uvicorn
- Port: `8000`
- Docker Image: `fastapi-docker`

---

## 🚀 How to Run the Projects

### Next.js
```bash
docker build -t nextjs-docker .
docker run -p 3000:3000 nextjs-docker
Open: http://localhost:3000

### FastApi

docker build -t fastapi-docker .
docker run -p 8000:8000 fastapi-docker
Open: http://localhost:8000


## 🖼️ Docker Desktop Screenshots
Docker Images

Running Containers

# ✅ Assignment Completed

- Dockerfiles created

- Images built successfully

- Containers running successfully

- Screenshots attached