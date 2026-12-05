# Microservices Task

A containerized microservices project comprising **User**, **Product**, **Order**, and **Gateway** services orchestrated with Docker Compose. This guide covers starting the stack, verifying each service endpoint, and resolving common setup issues.

---

## Services Overview

| Service | Port | Direct Endpoint | Gateway Endpoint |
| :--- | :--- | :--- | :--- |
| **User Service** | `3000` | `http://localhost:3000/users` | `http://localhost:3003/api/users` |
| **Product Service** | `3001` | `http://localhost:3001/products` | `http://localhost:3003/api/products` |
| **Order Service** | `3002` | `http://localhost:3002/orders` | `http://localhost:3003/api/orders` |
| **Gateway Service** | `3003` | `http://localhost:3003/api` | — |

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose installed and running
- `curl` or a web browser for testing endpoints

---

## Getting Started

### 1. Start All Services

From the project root directory, build and start all containers:

```bash
docker-compose up --build
```

> **Tip:** Add `-d` (`docker-compose up -d --build`) to run containers in the background.

<img width="1562" height="691" alt="Screenshot 2026-12-05 at 4 41 25 PM" src="https://github.com/user-attachments/assets/81d917d0-ae5e-43bf-a4d7-5f0f99d8dafe" />

### 2. Verify Containers Are Running

Once startup finishes, confirm all four services are active and listening on their assigned ports:

<img width="2176" height="631" alt="Screenshot 2026-12-05 at 4 41 46 PM" src="https://github.com/user-attachments/assets/65cc2a76-7789-4c76-ad7f-fc57c5b1e362" />

<img width="2175" height="650" alt="Screenshot 2026-12-05 at 4 48 01 PM" src="https://github.com/user-attachments/assets/7af1cd41-96e1-4b8d-8a10-c01ec3b61a17" />

### 3. Stop All Services

To stop and remove running containers when finished:

```bash
docker-compose down
```

---

## Testing Endpoints

### User Service
- **Base URL:** `http://localhost:3000`
- **List Users:** [http://localhost:3000/users](http://localhost:3000/users)

```bash
curl http://localhost:3000/users
```

<img width="358" height="381" alt="Screenshot 2026-12-05 at 5 15 29 PM" src="https://github.com/user-attachments/assets/1faf8e38-051d-452c-8e81-a7f94d74c326" />

---

### Product Service
- **Base URL:** `http://localhost:3001`
- **List Products:** [http://localhost:3001/products](http://localhost:3001/products)

```bash
curl http://localhost:3001/products
```

<img width="332" height="424" alt="Screenshot 2026-12-05 at 5 16 17 PM" src="https://github.com/user-attachments/assets/c0632282-b8c6-484c-80f5-3f9a6edcff72" />

---

### Order Service
- **Base URL:** `http://localhost:3002`
- **List Orders:** [http://localhost:3002/orders](http://localhost:3002/orders)

```bash
curl http://localhost:3002/orders
```

<img width="339" height="185" alt="Screenshot 2026-12-05 at 5 16 48 PM" src="https://github.com/user-attachments/assets/bb32a28d-bee4-424f-8a34-60713923d18d" />

---

### Gateway Service
- **Base URL:** `http://localhost:3003/api`

#### Users via Gateway
```bash
curl http://localhost:3003/api/users
```

<img width="439" height="390" alt="Screenshot 2026-12-05 at 5 11 47 PM" src="https://github.com/user-attachments/assets/18f60ec3-f6f8-4cc4-8b99-a466773d9f58" />

#### Products via Gateway
```bash
curl http://localhost:3003/api/products
```

<img width="350" height="398" alt="Screenshot 2026-12-05 at 5 12 41 PM" src="https://github.com/user-attachments/assets/d3205c3d-22e6-4aed-91a1-f3eebb5a8684" />

#### Orders via Gateway
```bash
curl http://localhost:3003/api/orders
```

<img width="343" height="229" alt="Screenshot 2026-12-05 at 5 13 39 PM" src="https://github.com/user-attachments/assets/30c1eb1c-b314-445a-8416-748c43acb9f8" />

---

## Troubleshooting

### Port Already in Use (`3000`–`3003`)
If Docker fails with `Bind for 0.0.0.0:300X failed: port is already allocated`, another local process is occupying that port.
- **macOS / Linux:** Find the process with `lsof -i :3000` and stop it (`kill -9 <PID>`).
- **Windows (PowerShell):** Run `netstat -ano | findstr :3000` and stop it (`taskkill /PID <PID> /F`).
- Alternatively, remap the host port in `docker-compose.yml` (for example, `"3010:3000"`).

### `Connection Refused` or `502 Bad Gateway` on Gateway Routes
- **Services still initializing:** Wait a few seconds after `docker-compose up` and retry the request.
- **Container networking:** Inside Docker, the Gateway must call downstream services by their `docker-compose.yml` service names (e.g., `http://user-service:3000`), not `localhost`.

### Container Crashes or Fails to Start
Check container status and inspect logs for the failing service:

```bash
docker-compose ps
docker-compose logs -f <service-name>
```

### Code Changes Are Not Reflected
Docker reuses cached images by default. Rebuild the images after modifying source code or dependencies:

```bash
docker-compose up --build --force-recreate
```

### Docker Daemon Not Running
If you see `Cannot connect to the Docker daemon`, start **Docker Desktop** (macOS/Windows) or run `sudo systemctl start docker` (Linux), then retry.

### Clean Reset
If containers or networks enter a broken state, tear down the environment and start fresh:

```bash
docker-compose down -v --remove-orphans
docker-compose up --build
```
