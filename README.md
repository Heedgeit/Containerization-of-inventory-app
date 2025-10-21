# 🐳 Full-Stack Web Application with Docker Compose

This repository contains a **Dockerized full-stack web application** that includes:
- A **React frontend** (written by **Tolusko**)
- A **FastAPI backend** (built following **Tolusko’s tutorial**)
- A **PostgreSQL database** for persistent storage

---

## 📦 Overview

This setup demonstrates how to containerize and connect multiple services (frontend, backend, and database) using **Docker Compose**.

### 🧩 Services Included

| Service | Description | Port |
|----------|--------------|------|
| **db** | PostgreSQL database used for backend data storage | Internal only |
| **backend** | FastAPI backend serving APIs and connecting to the database | 8000 |
| **frontend** | React app served via Nginx | 80 |

All services run on a shared Docker network (`app-network`).

---

## ⚙️ Dockerfile Summaries

### 🐍 Backend (`./backend/Dockerfile`)
```dockerfile
FROM python:3.11-slim
WORKDIR /app

# Install system dependencies for psycopg2 and others
RUN apt-get update && apt-get install -y \
    build-essential \
    libpq-dev \
    gcc \
 && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

The backend is built using **FastAPI** and connects to the PostgreSQL database via environment variables defined in the `docker-compose.yml` file.

---

### ⚛️ Frontend (`./frontend/Dockerfile`)
```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

The frontend was **developed by Telusko**, and his tutorial was also followed for setting up and containerizing the backend. The frontend folder in this repo contains the Dockerfile, nginx folder and the src\app.js  file edited for nginx connection, it can then then be combined with the Telusko frontend git repo that will be downloaded below under credit section. 

---

## 🧱 Docker Compose Configuration

The `docker-compose.yml` defines all services, networks, and volumes required for this setup.

```yaml
services:
  db:
    image: postgres:17
    container_name: postgres-db
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres_data:/var/lib/postgresql/data 
    networks:
      - app-network 

  backend:
    build: ./backend
    container_name: fastapi-backend
    restart: always
    depends_on:
      - db
    environment:
      DATABASE_URL: ${DATABASE_URL}
    ports:
      - "8000"
    networks:
      - app-network

  frontend:
    build: 
      context: ./frontend
    container_name: react-frontend
    restart: always
    depends_on:
      - backend
    ports:
      - "80:80"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  postgres_data:
```

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd <your-project-folder>
```

### 2. Create an `.env` File
Before running, create a `.env` file in the root directory containing:
```env
POSTGRES_USER=your_username
POSTGRES_PASSWORD=your_password
POSTGRES_DB=your_database
DATABASE_URL=postgresql+psycopg2://your_username:your_password@db:5432/your_database
```

### 3. Build and Run the Containers
```bash
docker-compose up --build
```

### 4. Access the Application
- **Frontend (React):** http://localhost  
- **Backend (FastAPI):** http://localhost:8000/docs  
- **Database:** Internal container (not exposed to host)

---

## 🧰 Useful Docker Commands

| Command | Description |
|----------|-------------|
| `docker ps` | List running containers |
| `docker-compose up -d` | Start containers in detached mode |
| `docker-compose down` | Stop and remove containers, networks, and volumes |
| `docker system prune -a` | Remove all unused Docker data (⚠️ careful!) |

---

## 🧠 Technologies Used

- **React** (Frontend by Telusko)
- **FastAPI** (Backend based on Telusko’s tutorial)
- **PostgreSQL** (Database)
- **Nginx** (Frontend static file serving)
- **Docker & Docker Compose** (Container orchestration)

---

## 🙌 Credits

Special thanks to **Telusko** for his React frontend and tutorial that guided the FastAPI backend development and containerization process. 
The github link to the react.js code : https://github.com/navinreddy20/fastapi-demo/tree/products-get-post1/frontend.
Link to Youtube video for setup : https://www.youtube.com/watch?v=Rf9jbnzt2UU&list=PLsyeobzWxl7qF4ASwCZZDXor_Y0YJ3Qfc&index=2

---

## 📝 License

This project is open for educational and development purposes.  
You may modify, extend, and adapt it for your use.
