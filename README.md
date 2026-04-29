# django-todo-deploy
A simple todo app built with Django — containerized with Docker and deployed via GitHub Actions CI/CD to Oracle Cloud.

![todo App](./staticfiles/todo.png)

## What's New
- Dockerized with a production-ready Dockerfile
- Docker Compose setup for easy deployment
- GitHub Actions CI/CD pipeline (CI → CD to Oracle Cloud VM)

## Tech Stack
- Python / Django
- SQLite (persisted via Docker volume)
- Docker & Docker Compose
- GitHub Actions
- Oracle Cloud VM

## Prerequisites
- Docker & Docker Compose installed
- Docker Hub account
- Oracle Cloud VM (for deployment)

## Run Locally with Docker

### 1. Clone the repo
```bash
git clone https://github.com/mananurrehman/django-todo-deploy.git
cd django-todo-deploy
```

### 2. Build and run
```bash
docker compose up -d
```

### 3. Access the app
Head over to http://localhost:5003/todos

## GitHub Actions CI/CD Setup

Before pushing, configure these secrets in your GitHub repo:
**Settings → Secrets and variables → Actions**

| Secret Name | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub Personal Access Token |
| `SSH_HOST` | Oracle Cloud VM public IP |
| `SSH_USER` | VM username (e.g. `ubuntu` or `opc`) |
| `SSH_PRIVATE_KEY` | Private key to SSH into your VM |

## Pipeline Flow

Push to main
↓
CI Workflow → Build Docker image → Push to Docker Hub
↓ (only if CI passes)
CD Workflow → SSH into Oracle VM → git pull → docker compose up

## Deployment

App is live on Oracle Cloud and accessible at:

> http://<your-vm-public-ip>:5003/todos

## Notes
- SQLite database is persisted on the VM via Docker volume — data survives redeployments
- To create an admin user, exec into the running container:
```bash
docker exec -it <container_name> python manage.py createsuperuser
```

Cheers and Happy Coding :)