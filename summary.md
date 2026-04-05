# Lab 11: Dockerized 🐳 Flask App with Structured Logging — Command & Results Summary

## Step-by-Step Command Sequence

```python
# 1. Check Docker installation
!docker --version  # Check Docker is installed and running

# 2. (Optional) Check Python version
!python --version  # Ensure Python 3.11 is available

# 3. Create and activate a virtual environment
!python -m venv venv  # Create venv
!./venv/Scripts/Activate.ps1  # Activate venv (PowerShell)

# 4. Install dependencies
!pip install -r requirements.txt  # Install project requirements

# 5. Run the app locally to verify
!python app.py  # Start Flask app (local, not Docker)

# 6. Build and run with Docker Compose
!docker compose up --build  # Build and run the app in Docker

# 7. (If Docker build fails) Prune Docker build cache
!docker builder prune -a  # Clean up Docker build cache

# 8. (Re)build and run after pruning
!docker compose up --build  # Rebuild and run again

# 9. Stop the running containers
!docker compose down  # Stop and remove containers
```

---

## Purpose & Learning Summary

This lab guides you through containerizing a Flask web application using Docker and Docker Compose, then enhancing it with structured (JSON) logging for observability.

- **Docker** allows you to package your app and all its dependencies into a portable container, ensuring it runs the same everywhere. [Docker overview](https://www.docker.com/products/docker-desktop)
- **Docker Compose** orchestrates multi-container setups and simplifies running your app with a single command. [Compose docs](https://docs.docker.com/compose/)
- **Structured Logging** (using Python's `logging` module and a custom JSON formatter) makes your logs machine-readable, easier to search, and more useful for debugging and monitoring. We added logging to API, authentication, and profile routes, capturing context like user ID, endpoint, and error details.

**Key README links:**
- [Task 1: Dockerfile](#task-1-create-a-dockerfile)
- [Task 2: docker-compose.yml](#task-2-create-docker-composeyml)
- [Task 3: Verify Docker Compose](#task-3-verify-docker-compose)
- [Task 4: Add Structured Logging](#task-4-add-structured-logging)

---

## Results & Proof

### 1. Docker Compose Build & Run Output
![Docker Compose Terminal Output](screenshots/docker_compose_terminal.png)

### 2. App Running in Browser
![App in Browser](screenshots/app_browser.png)

### 3. Docker Desktop with JSON Logs
![Docker Desktop Logs](screenshots/docker_desktop_logs.png)


