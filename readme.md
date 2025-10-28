
# 🧮 FastAPI Calculator – Module 8 Assignment

This project is a full-stack web application built with **FastAPI**, designed as part of the NJIT Web Development with Python course (Module 8). It demonstrates key components of a production-ready application including:

- RESTful API endpoints
- Unit, integration, and end-to-end testing
- Logging and error handling
- Docker containerization
- GitHub Actions for continuous integration

---

## 🚀 Features

- ✅ Four arithmetic operations: Add, Subtract, Multiply, Divide
- 🧪 Comprehensive test suite:
  - Unit tests for core logic (`operations.py`)
  - Integration tests for API endpoints (`main.py`)
  - End-to-end tests using Playwright
- 📋 Logging for operations and errors
- 🐳 Dockerized for easy deployment
- 🔄 CI/CD pipeline via GitHub Actions

---

## 🐳 Docker Hub Repository

You can pull and run the container directly from Docker Hub:

👉 [danatryon/601_module8 on Docker Hub](https://hub.docker.com/repository/docker/danatryon/601_module8/general)

```bash
docker pull danatryon/601_module8:latest
docker run -p 8000:8000 danatryon/601_module8
```

---

## 🛠️ Local Development

### Clone and Setup
```bash
git clone https://github.com/danatryon/assignment8.git
cd assignment8
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Run the App
```bash
uvicorn main:app --reload
```

### Run Tests
```bash
pytest
```

---

## 🐳 Docker Compose (Dev Mode)

```bash
docker-compose up --build
```

This uses live code mounting and `--reload` for rapid development.


---

## 📁 Project Structure

```
assignment8/
├── main.py
├── app/operations
│   ├── __init__.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .github/workflows/ci.yml
└── README.md
```

---



