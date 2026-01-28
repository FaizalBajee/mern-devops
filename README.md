# 🚀 Dockerized MERN App with CI/CD Pipeline

A production-ready MERN (MongoDB, Express, React, Node.js) application with Docker containerization, Nginx reverse proxy, and automated CI/CD pipeline using GitHub Actions.

---

## 📋 Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Nginx (Reverse Proxy)             │
│                       Port 80                        │
└──────────────┬──────────────────────────────────┬───┘
               │                                  │
        ┌──────▼─────────┐           ┌───────────▼──────┐
        │    Frontend     │           │    Backend       │
        │   React + Vite  │           │  Node + Express  │
        │   Port 3000     │           │   Port 5000      │
        │  (via Docker)   │           │  (via Docker)    │
        └────────────────┘           └──────────────────┘
                                              │
                                     ┌────────▼────────┐
                                     │   MongoDB       │
                                     │  (Optional)     │
                                     └─────────────────┘
```

---

## 🛠️ Tech Stack

- **Frontend:** React 19 + Vite
- **Backend:** Node.js 18 + Express
- **Containerization:** Docker & Docker Compose
- **Web Server:** Nginx (Alpine)
- **CI/CD:** GitHub Actions
- **Package Manager:** npm

---

## 📦 Project Structure

```
mern-devops-showcase/
├── backend/                    # Node.js Express server
│   ├── Dockerfile
│   ├── package.json
│   ├── .env
│   └── server.js
│
├── frontend/                   # React Vite app
│   └── frontend/
│       ├── Dockerfile
│       ├── package.json
│       ├── vite.config.js
│       ├── src/
│       │   ├── App.jsx
│       │   ├── main.jsx
│       │   └── assets/
│       └── public/
│
├── nginx/                      # Nginx reverse proxy config
│   └── nginx.conf
│
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD Pipeline
│
├── docker-compose.yml          # Orchestrate all services
├── .env.example                # Environment variables template
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose installed
- Git for version control
- Node.js 18+ (for local development)

### Installation & Running

#### 1️⃣ Clone & Setup

```bash
git clone <your-repo-url>
cd mern-devops-showcase
```

#### 2️⃣ Create Environment Files

```bash
# Create .env files from examples
cp .env.example .env
cp backend/.env.example backend/.env  # if available
```

#### 3️⃣ Build & Run with Docker

```bash
# Build all images and start services
docker-compose up --build

# Run in detached mode (background)
docker-compose up -d --build
```

#### 4️⃣ Access the Application

- **Frontend:** http://localhost
- **Backend API:** http://localhost/api
- **Health Check:** http://localhost/api/health

### Stopping Services

```bash
# Stop all running containers
docker-compose down

# Remove volumes as well
docker-compose down -v
```

---

## 🐳 Docker Configuration Explained

### Backend Dockerfile
```dockerfile
FROM node:18-alpine          # Lightweight Node.js image
WORKDIR /app
COPY package*.json ./        # Copy dependencies
RUN npm install
COPY . .                     # Copy source code
EXPOSE 5000
CMD ["node", "server.js"]
```

**Why Alpine?** Smaller image size (~160MB vs 900MB) = faster builds & deployments

### Frontend Dockerfile (Multi-Stage Build)
```dockerfile
# Stage 1: Build
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build            # Production build

# Stage 2: Serve
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

**Benefits:**
- Only production artifacts in final image
- Reduces image size from ~500MB to ~25MB
- Faster deployments

### Nginx Reverse Proxy
```nginx
server {
    listen 80;

    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri /index.html;  # SPA routing
    }

    location /api {
        proxy_pass http://backend:5000;  # Routes to backend
    }
}
```

**Why Nginx?**
- Lightweight & fast
- Acts as reverse proxy
- Handles static files efficiently
- Enables SPA routing

---

## 🔄 Docker Compose Overview

```yaml
services:
  backend:      # Node.js Express server
  frontend:     # React app built with Vite
  nginx:        # Reverse proxy & static file server
```

**Key Features:**
- Services communicate via internal network
- Port 80 exposed (production standard)
- Service dependencies defined
- Automatic container networking

---

## 🔐 Environment Variables

Create `.env` file at root:

```env
PORT=5000
NODE_ENV=production
VITE_API_URL=/api
```

**Important:**
- Never commit `.env` to Git
- Use `.env.example` as template
- Backend reads from `backend/.env`
- Frontend reads from `.env` with `VITE_` prefix

---

## 🔁 CI/CD Pipeline (GitHub Actions)

### Workflow File: `.github/workflows/deploy.yml`

Triggers on:
- Push to `main` branch
- Pull requests

**Current Pipeline:**
1. Checkout code
2. Build Docker images
3. (Ready for): Push to registry, Deploy to cloud

### Running Locally

```bash
# Simulate CI/CD build
docker-compose build

# Verify all services start
docker-compose up
```

---

## 📝 Development Workflow

### Local Development (Without Docker)

```bash
# Backend
cd backend
npm install
npm start            # Uses nodemon for hot reload

# Frontend (in another terminal)
cd frontend
npm install
npm run dev          # Vite dev server
```

### With Docker (Production Simulation)

```bash
docker-compose up --build
```

---

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Find process using port 80
netstat -ano | findstr :80  # Windows
lsof -i :80                  # macOS/Linux

# Kill the process or change port in docker-compose.yml
```

### Container Exit Code Errors
```bash
# View logs
docker-compose logs backend
docker-compose logs frontend
docker-compose logs nginx

# Rebuild without cache
docker-compose build --no-cache
```

### Network Issues
```bash
# Verify services can reach each other
docker-compose exec frontend curl http://backend:5000/api/health
```

---

## 📚 Learning Outcomes

By completing this project, you've mastered:

✅ **Docker & Containerization**
- Building custom images
- Multi-stage builds for optimization
- Docker Compose orchestration

✅ **Production Setup**
- Reverse proxy architecture
- SPA routing in Nginx
- Environment-based configuration

✅ **CI/CD Automation**
- GitHub Actions workflows
- Automated testing & building
- Deployment readiness

✅ **DevOps Fundamentals**
- Container networking
- Service dependencies
- Production vs development setups

---

## 🔄 Next Steps

1. **Add Database:**
   - MongoDB container to docker-compose.yml
   - Connection string to backend

2. **Enhance CI/CD:**
   - Add tests before build
   - Push images to Docker Registry
   - Deploy to cloud (AWS, Azure, Vercel)

3. **Add Monitoring:**
   - Health checks
   - Logging & error tracking
   - Performance monitoring

4. **Security Improvements:**
   - HTTPS/SSL certificates
   - Authentication & authorization
   - Input validation

---

## 📞 Support & Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Docs](https://docs.docker.com/compose/)
- [GitHub Actions](https://docs.github.com/en/actions)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Vite Guide](https://vitejs.dev/guide/)

---

## 📄 License

MIT License - Feel free to use this project for learning and portfolio purposes.

---

## 🤝 Contributing

Suggestions for improvement? Feel free to:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

---

**Created with ❤️ for DevOps & Full-Stack Development Learning**
