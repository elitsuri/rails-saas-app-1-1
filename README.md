# rails-saas-app-1

> Rails SaaS App 1: SaaS platform with Rails, subscriptions, PostgreSQL, and Redis

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Ruby, Rails, MySQL, Redis, Active Job

## 🏗️ Architecture
Three-tier architecture: Ruby, Rails backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/rails-saas-app-1
cd rails-saas-app-1

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
