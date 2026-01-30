# Tier List Maker – Full Stack Deployment

A full-stack **Tier List Maker** web application deployed using **Docker Compose**, featuring a React frontend, Spring Boot backend, MySQL database, and Nginx reverse proxy with automatic HTTPS.

This repository contains the **deployment and configuration** for the entire system.

---

## Services

| Service   | Description |
|----------|-------------|
| frontend | React application served via Nginx |
| backend  | Spring Boot REST API |
| mysql    | MySQL 8 database with persistent volume |
| nginx    | Reverse proxy with automatic HTTPS |
| acme    | Let's Encrypt SSL certificate management |

---

## Related Repositories

- **Frontend (React)**  
  https://github.com/taro5453/tier-list-maker-frontend

- **Backend (Spring Boot)**  
  https://github.com/taro5453/tier-list-maker-backend

---

## Setup Instructions

### 1 Create environment file
Edit .env with your own values.
```bash
cp .env.example .env
```
### 2 Start the system
```bash
docker compose up -d
```

---

## Environment Variables
|Variable	| Description |
|----------|-------------|
|MYSQL_ROOT_PASSWORD	| MySQL root password|
|MYSQL_DATABASE	|Application database name|
|MYSQL_USER	|Database user|
|MYSQL_PASSWORD	|Database password|
|FRONTEND_HOST	|Frontend domain|
|BACKEND_HOST	| Backend domain|
|LETSENCRYPT_EMAIL |	Email for SSL certificates|