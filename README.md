# django-docker-app

![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?logo=docker) ![Python](https://img.shields.io/badge/Python-3.7-3776AB?logo=python) ![AWS ECR](https://img.shields.io/badge/AWS-ECR-FF9900?logo=amazonaws) ![License](https://img.shields.io/badge/License-MIT-green)

> Containerized Django application using multi-stage Docker builds and Docker Compose — focused on production-grade security, image optimization, and ECR-based deployment workflows.

---

## Technologies Used

Docker · Docker Compose · Python 3.7 · Django 1.11 · AWS ECR · SQLite

---

## Overview

This project demonstrates how to containerize a legacy Django application using real-world DevOps practices. The focus is entirely on the container layer — not application development — covering secure image construction, environment-based configuration, persistent storage, and production-aligned deployment workflows.

### What This Project Demonstrates

- Multi-stage Docker builds (build-time vs runtime separation)
- Running containers as a non-root user
- Secret-free images with runtime environment variable injection
- Data persistence using Docker-managed volumes
- Health checks for container lifecycle management
- ECR-based image pull workflow mirroring CI/CD pipelines
- Debugging real container issues — permissions, volume ownership, SQLite behaviour

---

## Docker Architecture

### Multi-Stage Build

| Stage | Purpose |
|---|---|
| **Builder** | Installs Python dependencies, includes build tools, produces installable artifacts |
| **Runtime** | Minimal base image, copies only what's needed, runs as non-root user |

The result is a smaller, hardened image with a reduced attack surface.

### ECR Deployment Workflow

The `docker-compose.yml` pulls a prebuilt, versioned image from Amazon ECR rather than building locally — mirroring how real CI/CD pipelines work:

```
Build once in CI → Push to ECR → Runtime pulls immutable image
```

---

## Project Structure

```
django-docker-app/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
├── manage.py
└── example/
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

---

## Getting Started

### Prerequisites

- Docker
- Docker Compose v2

### Run the Application

```bash
# 1. Create your environment file
cp .env.example .env

# 2. Start the application
docker compose up --build

# 3. Open in browser
http://localhost:8000
```

---

## Environment Variables

Configuration is injected at runtime via environment variables. The `.env` file is never committed.

```env
SECRET_KEY=your-secret-key
DEBUG=true
ALLOWED_HOSTS=localhost,127.0.0.1
```

Use `.env.example` as a reference template.

---

## Security Considerations

- App runs as a **non-root user** — file permissions explicitly managed
- **No secrets baked into the image** — all config injected at runtime
- `.env` excluded from version control
- Minimal runtime image reduces attack surface

---

## Volumes & Health Check

**Volume** — SQLite data persisted across container restarts:
```
sqlite-data:/app/db.sqlite3
```

**Health Check** — Docker monitors app availability:
```bash
curl -f http://localhost:8000/ || exit 1
```

---

## Design Decisions

- **SQLite** used intentionally for simplicity; production would use PostgreSQL or MySQL
- **Django dev server** kept to focus scope on Docker fundamentals, not app config
- **ECR pull workflow** chosen over local builds to demonstrate CI/CD-aligned practices
- **Non-root execution** and explicit volume permissions included to reflect real container hardening

---

## Common Issues Covered

This project intentionally addresses real-world Docker problems:

- Permission errors with mounted volumes
- SQLite write access when running as non-root
- Docker build layer caching behaviour
- Environment variable injection patterns
- Health check failure scenarios

---

## Future Enhancements

- [ ] Replace SQLite with PostgreSQL
- [ ] Switch runtime server to Gunicorn
- [ ] Add CI pipeline for automated image builds and ECR pushes
- [ ] Add image size validation step in CI

---

## Author

**Manibharati Mudaliyar**  
[LinkedIn](https://linkedin.com/in/mmudaliyar) · [GitHub](https://github.com/manimudaliyar)
