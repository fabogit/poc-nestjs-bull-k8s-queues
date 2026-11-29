# nestjs-bull-k8s-queues

> A scalable, distributed job processing pipeline built with NestJS v10 and Bull Queue backed by Redis, packaged with Docker and orchestrated on Kubernetes via Helm with horizontal multi-replica worker concurrency.

**Inception (First Commit):** `2025-01-08` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `Asynchronous Queueing / Cloud Native`

---

## 📌 Architecture & Overview

`nestjs-bull-k8s-queues` is an architectural proof-of-concept demonstrating how to decouple computationally intensive, long-running background tasks (such as media transcoding) from client-facing HTTP ingestion APIs. The application uses `@nestjs/bull` (built on top of Redis Streams / sorted sets via Bull) to offload tasks to an asynchronous queue, containerizes the runtime with Docker, and orchestrates a 5-replica worker pool on Kubernetes using Helm.

```
                             +-------------------------------------------------------------+
                             |                     Kubernetes Cluster                      |
                             |                                                             |
                             |   +-----------------------------------------------------+   |
                             |   |        Service: nestjs-bull-redis-master            |   |
                             |   |                     (Port: 6379)                    |   |
                             |   +--------------------------+--------------------------+   |
                             |                              ^                              |
                             |                              | (Bull Queue: 'transcode')    |
                             |                              v                              |
                             |   +-----------------------------------------------------+   |
                             |   |          Deployment: nestjs-bull (5 Replicas)        |   |
                             |   |                                                     |   |
                             |   |   +-----------------+         +-----------------+   |   |
                             |   |   | Pod 1 (App+Work)|         | Pod 2 (App+Work)|   |   |
                             |   |   +-----------------+         +-----------------+   |   |
                             |   |   +-----------------+         +-----------------+   |   |
                             |   |   | Pod 3 (App+Work)|         | Pod 4 (App+Work)|   |   |
                             |   |   +-----------------+         +-----------------+   |   |
                             |   |   +-----------------+                               |   |
                             |   |   | Pod 5 (App+Work)|                               |   |
                             |   |   +-----------------+                               |   |
                             |   +--------------------------+--------------------------+   |
                             |                              ^                              |
                             |                              | NodePort :3000               |
                             |   +--------------------------+--------------------------+   |
                             |   |               Service: nestjs-bull                  |   |
                             |   +-----------------------------------------------------+   |
                             +------------------------------+------------------------------+
                                                            ^
                                                            | HTTP POST /transcode
                                                            |
                                                   [ External Client ]
```

### Context & Design Motivation

* **Context:** Architectural demonstration of asynchronous task offloading, containerized deployment, and cloud-native orchestration. It evaluates how NestJS handles distributed background job processing when deployed across multiple Kubernetes pod replicas competing for jobs on a single Redis master.
* **Key Patterns:**
  * **Producer-Consumer Pattern:** The HTTP controller acts as a producer that quickly writes jobs to Redis and immediately returns an HTTP 201 response, while consumer processors asynchronously handle queue events.
  * **Competing Consumers:** All running pod replicas connect to the same Redis `transcode` queue. Bull coordinates atomic job locks using Redis Lua scripts, ensuring each job is executed by exactly one worker.
  * **Cloud-Native Packaging:** Declarative deployment via Helm v3 with Bitnami Redis subchart dependency (`redis-20.7.0`), supporting seamless local Minikube orchestration.

---

## 🛠 Tech Stack

* **Runtime & Framework:** Node.js (>= 20), TypeScript 5.7, NestJS 10.4 (`@nestjs/core`, `@nestjs/common`, `@nestjs/config`, `@nestjs/platform-express`)
* **Queue & Cache Broker:** `@nestjs/bull` 10.2.3, `bull` 4.16.5, Redis 7 (via Bitnami Redis Helm chart `20.7.0` for Kubernetes; official `redis:latest` for Docker Compose)
* **Containerization & Orchestration:** Docker (multi-stage Alpine Linux with pnpm), Kubernetes, Helm v3, Minikube
* **Package Management & Tooling:** pnpm, Jest 29.7, Supertest 7.0, ESLint 8.57, Prettier 3.4

---

## ✨ Features & Endpoints

* **Non-Blocking Job Ingestion:** Immediate HTTP acknowledgment upon job dispatching without blocking the Node.js event loop.
* **Simulated Long-Running Tasks:** Consumer worker processes tasks with simulated processing delay (2000ms) and structured timestamped logging.
* **Horizontal Scaling:** Deployment pre-configured with 5 pod replicas to validate competing consumer behavior and load distribution.
* **Multi-Stage Docker Packaging:** Minimal Docker Alpine image separating build dependencies from production runtime via `pnpm`.
* **Helm Chart Orchestration:** Bundled Helm chart managing both application deployment, service definition, and Redis dependency.

### Key API Routes & Queue Interfaces

| Method / Protocol | Route / Queue Name | Handler | Description |
|---|---|---|---|
| `POST` | `/transcode` | `AppController.transcode()` | Ingests a transcoding request and pushes `{ fileName: './file.mp3' }` to the queue. |
| `BULL QUEUE` | `transcode` | `TranscodeConsumer.transcode()` | Consumes jobs from Redis, simulates 2-second processing delay, and logs completion. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 20.x`
* pnpm `>= 9.x`
* Docker & Docker Compose
* Minikube & `kubectl` (for Kubernetes deployment)
* Helm v3 (for Helm chart deployment)

---

### Local Development Workflow

#### 1. Clone & Install Dependencies

```bash
git clone https://github.com/fabogit/poc-nestjs-bull-k8s-queues.git
cd poc-nestjs-bull-k8s-queues

# Install project dependencies
pnpm install
```

#### 2. Configure Environment

Create a `.env` file in the root directory:

```env
PORT=3000
REDIS_HOST=localhost
REDIS_PORT=6379
```

#### 3. Start Redis via Docker Compose

```bash
docker compose up -d
```

Verify that Redis is healthy and listening on port `6379`:

```bash
docker compose ps
```

#### 4. Run the Application

```bash
# Start in watch/development mode
pnpm run start:dev

# Or production build & start
pnpm run build
pnpm run start:prod
```

#### 5. Dispatch a Test Job

Send a `POST` request to `/transcode`:

```bash
curl -X POST http://localhost:3000/transcode
```

Observe console output from `TranscodeConsumer`:

```text
[TranscodeConsumer] Transcoding message: 1
[TranscodeConsumer] Object: { "fileName": "./file.mp3" }
[TranscodeConsumer] Transcoding complete for job: 1
```

---

### Kubernetes Deployment via Helm

The repository includes a ready-to-deploy Helm chart in `k8s/nestjs-bull` configured with a Bitnami Redis dependency.

#### 1. Start Local Cluster (Minikube)

```bash
minikube start --driver=docker
```

#### 2. Build and Tag Container Image

Build the multi-stage Docker image:

```bash
docker build -t fabodhub/nestjs-bull:latest .

# If using Minikube's built-in Docker daemon directly:
# eval $(minikube docker-env)
# docker build -t fabodhub/nestjs-bull:latest .
```

#### 3. Update Helm Dependencies

Fetch and update the Bitnami Redis chart dependency:

```bash
cd k8s/nestjs-bull
helm dependency update
```

#### 4. Install Helm Release

Deploy the application and Redis into the Kubernetes cluster:

```bash
helm install nestjs-bull .
```

#### 5. Verify Pods and Services

```bash
kubectl get pods
# Expected: 5 nestjs-bull replicas + 1 nestjs-bull-redis-master pod

kubectl get services
```

#### 6. Access the Application via NodePort

Retrieve the allocated NodePort or use Minikube's service tunnel:

```bash
# Option A: Minikube Service URL
minikube service nestjs-bull --url

# Option B: Direct curl using Minikube IP and NodePort
MINIKUBE_IP=$(minikube ip)
NODE_PORT=$(kubectl get service nestjs-bull -o jsonpath='{.spec.ports[0].nodePort}')
curl -X POST http://${MINIKUBE_IP}:${NODE_PORT}/transcode
```

#### 7. Stream Pod Logs

Monitor job processing across all 5 replicas:

```bash
kubectl logs -l app=nestjs-bull --follow --max-log-requests=10
```

---

### Running Tests

```bash
# Unit tests
pnpm run test

# End-to-end (e2e) tests
pnpm run test:e2e

# Test coverage
pnpm run test:cov
```

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
