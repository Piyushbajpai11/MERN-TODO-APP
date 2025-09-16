# 📋 MERN TODO App  

A **production-ready full-stack Todo Application** built using the **MERN stack (MongoDB, Express, React, Node.js)**.  
This project demonstrates not only **frontend + backend development** but also **Dockerization, CI/CD pipelines, and deployment** — showcasing complete DevOps integration.  

🚀 **Live Demo**: [todo-app-b96a5.web.app](https://todo-app-b96a5.web.app)  

---

## ✨ Features

- 🔐 User Authentication with JWT  
- 📝 Create, update, delete, and manage todos  
- 📧 Email notifications via Gmail (App Password integration)  
- 📱 Responsive React frontend  
- 🐳 Dockerized frontend & backend services  
- ⚡ Reverse proxy + static file serving using **Nginx**  
- 🔄 CI/CD pipelines with **GitHub Actions** & **GitLab CI**  
- 📦 Orchestrated with **docker-compose**  

---

## 🛠️ Tech Stack

**Frontend**: React, CSS, Axios, Nginx  
**Backend**: Node.js, Express.js, MongoDB, Nodemailer  
**Database**: MongoDB (Atlas / Local)  
**Authentication**: JWT  
**DevOps / Deployment**:  

- Docker + Docker Compose  
- Nginx (reverse proxy for React build)  
- GitHub Actions (workflow automation)  
- GitLab CI (CI/CD pipeline)  
- Firebase Hosting (frontend live preview)  

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Piyushbajpai11/MERN-TODO-APP.git
cd MERN-TODO-APP
```

### Install Dependencies

```bash
cd frontend
npm install

cd ../backend
npm install
```

### 3️⃣ Environment Variables

```bash
MONGO_URI=your-mongodb-uri
GMAIL_USERNAME=your-gmail-id
GMAIL_PASSWORD=your-google-app-password
PORT=8000
JWT_SECRET=your-secret-key
```

### 4️⃣ Run the app (local)

Backend:

```bash
cd backend
nodemon server
```

Frontend:

```bash
cd ../frontend
npm start
```

### 🐳 Run with Docker

#### Build & Run Services

From the root directory:

```bash
docker-compose up --build
```

- Backend → Runs on port 8000
- Frontend → Served via Nginx on port 3000

### 📂 Project Structure

```bash
MERN-TODO-APP/
│
├── backend/                # Express + MongoDB backend
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── scheduler/
│   ├── utils/
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
│
├── frontend/               # React frontend
│   ├── public/
│   ├── src/
│   ├── nginx.conf          # Nginx configuration for production
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml      # Orchestrates frontend & backend
├── gitlab-ci.yml           # GitLab CI/CD pipeline
├── .github/workflows/
│   └── docker.yml          # GitHub Actions workflow
├── .gitignore
└── README.md
```

### 🚀 Deployment

- Frontend: Deployed on Firebase Hosting → todo-app-b96a5.web.app
- Backend: Dockerized, can be deployed on AWS EC2 / Heroku / Render
- Reverse Proxy: Nginx inside frontend container
- CI/CD:
- GitHub Actions → Automated builds
- GitLab CI → Continuous integration pipeline

