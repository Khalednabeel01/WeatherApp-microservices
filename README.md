# 🌦️ WeatherApp Microservices

A comprehensive microservices-based weather application built with **Kubernetes**, **Docker**, **DevOps** best practices, and a modern architecture. This project demonstrates real-world deployment patterns and cloud-native application design.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Technologies](#technologies)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Services](#services)
- [Deployment](#deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

WeatherApp is a production-ready microservices application that provides:

- 🔐 **Authentication Service** - User registration, login, and JWT token management
- 🌤️ **Weather Service** - Real-time weather data fetching from external APIs
- 🌐 **Frontend UI** - Modern web interface for user interaction
- 🗄️ **MySQL Database** - Persistent data storage with Kubernetes StatefulSet
- ⚙️ **DevOps Ready** - Docker containerization, Kubernetes orchestration, and automated CI/CD

The project showcases best practices in:
- Microservices architecture
- Container orchestration with Kubernetes
- Infrastructure as Code (IaC)
- Automated CI/CD pipelines with GitHub Actions
- Service-to-service communication
- Database persistence in containers

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User Browser / Client                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              Kubernetes Ingress (NGINX)                       │
│           Reverse Proxy & Load Balancing                      │
└─────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                │             │             │
                ▼             ▼             ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │  Frontend    │ │     Auth     │ │   Weather    │
        │   Service    │ │   Service    │ │   Service    │
        │   (Node.js)  │ │     (Go)     │ │   (Python)   │
        │   :3000      │ │    :8080     │ │    :5000     │
        └──────────────┘ └──────────────┘ └──────────────┘
                │              │               │
                └──────────────┼───────────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │  MySQL Database      │
                    │  (StatefulSet)       │
                    │  :3306               │
                    └──────────────────────┘
```

---

## 📁 Project Structure

```
WeatherApp-microservices/
├── .github/
│   └── workflows/
│       └── main.yml              # GitHub Actions CI/CD pipeline
├── auth/                         # Authentication Microservice (Go)
│   ├── Dockerfile
│   ├── go.mod
│   ├── README.md
│   ├── main/
│   │   └── main.go
│   └── authdb/
│       └── authdb.go
├── weather/                      # Weather Microservice (Python)
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
├── UI/                           # Frontend Service (Node.js)
│   ├── Dockerfile
│   ├── package.json
│   ├── app.js
│   ├── public/
│   │   ├── index.html
│   │   ├── login.html
│   │   ├── signup.html
│   │   └── static/
│   │       ├── index.js
│   │       ├── login.js
│   │       ├── signup.js
│   │       └── site.webmanifest
├── kubernetes/                   # Kubernetes Configuration Files
│   ├── mysql/
│   │   ├── deployment.yml
│   │   ├── headless-service.yml
│   │   ├── init-job.yml
│   │   ├── service.yml
│   │   └── statefulset.yml
│   ├── ui/
│   │   ├── deployment.yml
│   │   ├── ingress.yml
│   │   └── service.yml
│   └── weather/
│       ├── deployment.yml
│       └── service.yml
├── mysql-init/
│   └── init.sql                  # Database initialization script
├── docker-compose.yml            # Docker Compose for local development
└── README.md                      # This file
```

---

## 💻 Technologies

### Backend Services
- **Go 1.x** - Auth Service (high-performance microservice)
- **Python 3.x** - Weather Service (Flask REST API)
- **Node.js** - Frontend Service (Express.js web server)

### Database
- **MySQL 5.7** - Relational database for user data

### Containerization & Orchestration
- **Docker** - Container runtime
- **Docker Compose** - Local multi-container orchestration
- **Kubernetes** - Production container orchestration
- **NGINX Ingress** - Reverse proxy and load balancing

### DevOps & CI/CD
- **GitHub Actions** - Automated build and deployment pipelines
- **Docker Hub** - Container registry

### External Services
- **RapidAPI** - Weather data provider (OpenWeather API)

---

## 📦 Prerequisites

### For Local Development (Docker Compose)
- Docker Desktop or Docker Engine
- Docker Compose v1.29+
- Git

### For Kubernetes Deployment
- Kubernetes cluster (Minikube, EKS, GKE, or AKS)
- `kubectl` CLI tool
- Helm (optional, for advanced deployments)
- NGINX Ingress Controller

### Environment Variables Required
```
DOCKER_USERNAME       # Docker Hub username
DOCKER_PASSWORD       # Docker Hub password (or token)
APIKEY               # RapidAPI key for weather service
```

---

## 🚀 Getting Started

### Option 1: Local Development with Docker Compose

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/WeatherApp-microservices.git
   cd WeatherApp-microservices
   ```

2. **Set up environment variables**
   ```bash
   export APIKEY="your-rapidapi-key-here"
   ```

3. **Start all services**
   ```bash
   docker-compose up -d
   ```

4. **Verify services are running**
   ```bash
   docker-compose ps
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Auth Service: http://localhost:8080
   - Weather Service: http://localhost:5000
   - MySQL: localhost:3306

6. **Stop services**
   ```bash
   docker-compose down
   ```

### Option 2: Kubernetes Deployment

1. **Prerequisites**
   ```bash
   # Ensure you have a Kubernetes cluster running
   kubectl cluster-info
   ```

2. **Create namespace**
   ```bash
   kubectl create namespace weatherapp
   ```

3. **Deploy MySQL Database**
   ```bash
   kubectl apply -f kubernetes/mysql/ -n weatherapp
   ```

4. **Deploy Auth Service**
   ```bash
   kubectl apply -f kubernetes/auth/ -n weatherapp
   ```

5. **Deploy Weather Service**
   ```bash
   kubectl apply -f kubernetes/weather/ -n weatherapp
   ```

6. **Deploy Frontend**
   ```bash
   kubectl apply -f kubernetes/ui/ -n weatherapp
   ```

7. **Set up Ingress**
   ```bash
   kubectl apply -f kubernetes/ui/ingress.yml -n weatherapp
   ```

8. **Check deployment status**
   ```bash
   kubectl get all -n weatherapp
   kubectl get ingress -n weatherapp
   ```

9. **Access the application**
   - Add to `/etc/hosts`: `127.0.0.1 weatherapp.local`
   - Visit: http://weatherapp.local

---

## 🔧 Services

### 1. Authentication Service (Go)
**Location:** `./auth/`

Handles user registration, login, and JWT token generation.

**Endpoints:**
- `POST /register` - Register new user
- `POST /login` - User login and token generation
- `GET /verify` - Verify JWT token

**Environment Variables:**
```
DB_HOST=mysql
DB_USER=authuser
DB_PASSWORD=my-secret-pw
DB_NAME=weatherapp
DB_PORT=3306
```

**Port:** 8080

### 2. Weather Service (Python/Flask)
**Location:** `./weather/`

Fetches real-time weather data from external APIs.

**Endpoints:**
- `GET /weather?city=<city_name>` - Get weather for specific city
- `GET /weather?lat=<lat>&lon=<lon>` - Get weather by coordinates

**Environment Variables:**
```
APIKEY=your-rapidapi-key
```

**Port:** 5000

**Dependencies:**
- Flask 3.0.3
- Flask-CORS 3.0.10
- Requests 2.26.0

### 3. Frontend Service (Node.js/Express)
**Location:** `./UI/`

Modern web interface for user interaction.

**Pages:**
- `/` - Home page
- `/login` - User login
- `/signup` - User registration

**Environment Variables:**
```
AUTH_HOST=auth
AUTH_PORT=8080
WEATHER_HOST=weather
WEATHER_PORT=5000
NODE_ENV=production
```

**Port:** 3000

**Dependencies:**
- Express 4.17.1
- Axios 0.24.0
- JWT (JSON Web Tokens)
- Winston (logging)

### 4. MySQL Database
**Port:** 3306

**Credentials:**
- Username: `authuser`
- Password: `my-secret-pw`
- Database: `weatherapp`

**Initialization:** Automatic via `mysql-init/init.sql`

---

## 📦 Deployment

### Docker Image Builds

All services are automatically built and pushed to Docker Hub via GitHub Actions CI/CD pipeline.

**Docker Hub Images:**
- `khalednabilsaad/auth-service:latest` - Auth microservice
- `khalednabilsaad/weather-service:latest` - Weather microservice
- `khalednabilsaad/frontend:latest` - Frontend service

### Building Images Locally

```bash
# Auth Service
docker build -t khalednabilsaad/auth-service:latest ./auth

# Weather Service
docker build -t khalednabilsaad/weather-service:latest ./weather

# Frontend
docker build -t khalednabilsaad/frontend:latest ./UI

# Push to Docker Hub
docker push khalednabilsaad/auth-service:latest
docker push khalednabilsaad/weather-service:latest
docker push khalednabilsaad/frontend:latest
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

**Location:** `.github/workflows/main.yml`

**Triggers:** Automatic on push to `main` branch

**Pipeline Steps:**
1. Checkout code
2. Authenticate with Docker Hub
3. Build and push Auth Service image
4. Build and push Weather Service image
5. Build and push Frontend image

**Prerequisites:**
- Add GitHub Secrets:
  - `DOCKER_USERNAME` - Docker Hub username
  - `DOCKER_PASSWORD` - Docker Hub access token

---

## ⚙️ Configuration

### Database Initialization

The database is automatically initialized with the schema and sample data from `mysql-init/init.sql`. To modify the initial schema:

1. Edit `mysql-init/init.sql`
2. Rebuild and deploy the containers

### Service Communication

Services communicate via:
- **Internal DNS (Kubernetes):** Service names are automatically resolvable
- **Docker Compose:** Services use container names as hostnames
- **Environment Variables:** Connection details passed at runtime

### Health Checks

MySQL includes a health check that:
- Tests database connectivity every 5 seconds
- Waits up to 5 seconds for response
- Retries up to 5 times before marking unhealthy

---

## 🛠️ Development

### Local Development Setup

```bash
# Install dependencies
cd auth && go mod download
cd ../weather && pip install -r requirements.txt
cd ../UI && npm install
cd ..

# Run services locally
docker-compose up -d
```

### Debugging

```bash
# View service logs
docker-compose logs -f auth
docker-compose logs -f weather
docker-compose logs -f frontend

# Access running container
docker-compose exec auth /bin/bash
docker-compose exec weather /bin/bash
docker-compose exec frontend /bin/sh
```

### Testing

```bash
# Test Auth Service
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"pass123"}'

# Test Weather Service
curl "http://localhost:5000/weather?city=Cairo"

# Test Frontend
curl http://localhost:3000
```

---

## 📊 Monitoring & Logging

### Logs
- **Frontend:** Express/Winston logs in `./UI`
- **Auth Service:** Go application logs
- **Weather Service:** Flask/Python logs
- **Database:** MySQL logs

### Kubernetes Monitoring

```bash
# Check pod status
kubectl get pods -n weatherapp

# View pod logs
kubectl logs -f <pod-name> -n weatherapp

# Describe pod for events
kubectl describe pod <pod-name> -n weatherapp

# Monitor resource usage
kubectl top nodes
kubectl top pods -n weatherapp
```

---

## 🔒 Security Considerations

1. **Credentials:** Store sensitive data in environment variables or Kubernetes secrets
2. **JWT Tokens:** Implement token refresh mechanism
3. **Rate Limiting:** Express Rate Limit is configured in frontend
4. **CORS:** Enabled for frontend-to-backend communication
5. **Database:** Change default credentials in production
6. **HTTPS:** Implement TLS in production Kubernetes setup

---

## 🚨 Troubleshooting

### Service Connection Issues
```bash
# Check service DNS resolution
kubectl exec -it <pod-name> -n weatherapp -- nslookup auth-service

# Verify inter-service connectivity
kubectl exec -it <pod-name> -n weatherapp -- curl http://auth-service:8080
```

### Database Connection Fails
```bash
# Verify MySQL StatefulSet
kubectl get statefulset -n weatherapp
kubectl get pvc -n weatherapp

# Check MySQL logs
kubectl logs -f statefulset/mysql -n weatherapp
```

### Images Not Pulling
```bash
# Verify Docker credentials
kubectl create secret docker-registry regcred \
  --docker-server=docker.io \
  --docker-username=<username> \
  --docker-password=<password>
```

---

## 📚 Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Go Documentation](https://golang.org/doc/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Express.js Documentation](https://expressjs.com/)

---

## 👨‍💻 Author

**Khaled Nabil Saad**

---

## 📄 License

This project is licensed under the ISC License - see the individual service files for details.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

**Last Updated:** May 2026

Made with ❤️ for DevOps and Kubernetes enthusiasts.
