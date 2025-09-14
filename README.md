# Flask Application - DevOps Hiring Test

## Overview

This project is a simple Flask web service designed for containerization and DevOps deployment practice. It provides two endpoints: a root greeting and a health check. The application is ready for local development, Docker containerization, and live reload using Docker Compose.

---

## Project Structure

- `app.py` &mdash; Main Flask application with routes.
- `requirements.txt` &mdash; Python dependencies.
- `Dockerfile` &mdash; Instructions to build a Docker image.
- `docker-compose.yml` &mdash; Local development setup with live reload.
- `.dockerignore` &mdash; Files excluded from Docker build context.
- `.gitignore` &mdash; Files excluded from Git version control.
- `README.md` &mdash; Project documentation.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd DevOpsHiring
```

---

### 2. Local Python Development

#### a. Create a Virtual Environment

```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

#### b. Install Dependencies

```bash
pip install -r requirements.txt
```

#### c. Run the Application

```bash
python app.py
```

Visit [http://localhost:5000](http://localhost:5000) in your browser.

---

## Docker Usage

### 1. Build the Docker Image

```bash
docker build -t flask-app .
```

### 2. Run the Docker Container

```bash
docker run -p 5000:5000 flask-app
```

Visit [http://localhost:5000](http://localhost:5000).

---

## Local Development with Docker Compose

### 1. Start the Development Environment

```bash
docker-compose up
```

- The app will be available at [http://localhost:5000](http://localhost:5000).
- Source code changes will trigger live reload.

---

## Endpoints

- `GET /` &mdash; Returns: **Hello, World from Flask!**
- `GET /health` &mdash; Returns: **I am healthy!**

---

## License

This project is licensed under the MIT License.

---

## Notes

- For production, use Gunicorn as the WSGI server (already configured in Dockerfile).
- For development, Docker Compose uses Flask’s built-in server for live reload.
- Update environment variables in `docker-compose.yml` as needed.

---