
# DevDeploy – Flask Notes Application

A simple Flask web application built as part of a DevOps learning task. This project demonstrates Git version control, Docker image creation, and running a containerized application.

## Project Overview

DevDeploy is a small Flask application with three endpoints. It was developed, tested, and packaged into a Docker container on an Ubuntu EC2 instance.

## Features

- Home route (`/`) – Displays a welcome message.
- Notes route (`/notes`) – Returns notes in JSON format.
- Health route (`/health`) – Returns application health status.

## Technologies Used

- Python
- Flask
- Git and GitHub
- Docker
- Ubuntu / AWS EC2

## DevOps Workflow

```mermaid
flowchart TD
    A["Develop Flask Application"] --> B["Test Application Routes"]
    B --> C["Track Changes with Git"]
    C --> D["Create Dockerfile"]
    D --> E["Build Docker Image"]
    E --> F["Run Docker Container"]
    F --> G["Test Container Endpoints"]
    G --> H["Inspect Docker Logs"]
    H --> I["Publish Project to GitHub"]
```

## Application Architecture

```mermaid
flowchart LR
    U["User or curl"] --> P["Host Port 8000"]
    P --> D["Docker Container"]
    D --> F["Flask Application"]
    F --> R1["GET /"]
    F --> R2["GET /notes"]
    F --> R3["GET /health"]
```

## Project Structure

```text
devdeploy/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/timmerjamshed/devdeploy.git
cd devdeploy
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
python app.py
```

## Build and Run with Docker

Build the Docker image:

```bash
docker build -t devdeploy .
```

Run the container:

```bash
docker run -d --name devdeploy-app -p 8000:8000 devdeploy
```

## Test Application Endpoints

```bash
curl http://localhost:8000/
curl http://localhost:8000/notes
curl http://localhost:8000/health
```

Expected health response:

```json
{"status":"ok"}
```

## View Container Logs

```bash
docker logs devdeploy-app
```

## Stop and Remove the Container

```bash
docker stop devdeploy-app
docker rm devdeploy-app
```

## Learning Objectives

- Initialize and manage a Git repository.
- Track changes using meaningful commits.
- Create a Dockerfile and Docker build context exclusions.
- Build and run a Docker image.
- Containerize a Flask application.
- Test application endpoints.
- Inspect container logs.
- Document a project for GitHub.

## Author

**Timmer Jamshed**

GitHub: [timmerjamshed](https://github.com/timmerjamshed)
