# PeerPrep

A technical-interview practice platform where two users are matched by topic and difficulty, then solve a coding question together in a shared editor with live chat. Built as a team project for NUS CS3219 (Software Engineering Principles and Patterns), AY2023/24.

**Stack:** React · Node.js / Express · Socket.IO · RabbitMQ · Redis · PostgreSQL · MongoDB · Docker · Kubernetes (GKE) · NGINX ingress

## Architecture

Six independently deployable services sit behind an NGINX ingress. Each service owns its own datastore.

```mermaid
flowchart LR
    UI[React frontend<br/>Monaco editor] --> ING[NGINX ingress]
    ING --> US[user-service]
    ING --> QS[question-service]
    ING --> MS[matching-service]
    ING --> CS[collab-service]
    ING --> HS[history-service]
    ING --> CH[chat-service]
    US --> UPG[(PostgreSQL)]
    QS --> MDB[(MongoDB)]
    MS --> MQ[[RabbitMQ]]
    MS --> MPG[(PostgreSQL)]
    CS --> RD[(Redis)]
    HS --> HPG[(PostgreSQL)]
    CH --> CPG[(PostgreSQL)]
```

| Service | What it does | Datastore |
| --- | --- | --- |
| user-service | User accounts, login and JWT auth | PostgreSQL |
| question-service | Question bank | MongoDB |
| matching-service | Queues users by topic and difficulty and pairs them | RabbitMQ, PostgreSQL |
| collab-service | Real-time shared code editor over Socket.IO | Redis |
| history-service | Each user's past sessions | PostgreSQL |
| chat-service | Real-time chat between matched users | PostgreSQL |

## Run locally

Requires Docker.

1. Add `backend/question-service/config/dbAdmin.js` with your MongoDB connection details and a JWT secret:

    ```js
    const username = "<mongodb-user>";
    const password = "<mongodb-password>";
    const clusterName = "<cluster>";
    const databaseName = "<database>";
    const jwtSecret = "<any 256-bit secret>";

    module.exports = { username, password, clusterName, databaseName, jwtSecret };
    ```

2. Add a `.env` file to `user-service`, `matching-service`, `collab-service`, `history-service` and `chat-service` under `backend/`, each holding the same secret:

    ```
    POSTGRES_JWT_SECRET="<the same 256-bit secret>"
    ```

3. Build and start everything:

    ```
    docker compose up --build
    ```

    Open `http://localhost:3000`. Use `docker compose up --build -d` to run in the background and `docker compose down` to stop and remove the containers.

## Deploy to Kubernetes

Kubernetes manifests for every service, its datastore and the ingress are in [`cloudFiles/`](cloudFiles). The step-by-step GKE guide is in [docs/DEPLOY.md](docs/DEPLOY.md).

## Report

The full project report is in [G22_Report.pdf](G22_Report.pdf).
