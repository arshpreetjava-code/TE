# Food Delivery Microservices — Overview

This repository contains a small microservices demo for a food-delivery-like system. It is organized as separate Spring Boot modules (each in its own folder) that communicate via Kafka. This top-level README documents the code, Dockerfiles, runtime configuration, Kafka topics, Swagger (OpenAPI) endpoints, and a suggested CI/CD pipeline for deploying the services to EC2 instances.

This file was generated automatically based on the repository contents and current configuration files.

---

## Table of contents
- Project overview
- Services and responsibilities
- Technology stack and versions
- Configuration and environment
- Kafka topics mapping
- How to build and run (locally and with Docker)
- Swagger / API docs
- Dockerfiles and image build guidance
- Example CI/CD pipeline for EC2 (GitHub Actions + Docker Hub / ECR) — recommended
- Deployment notes for EC2 instances
- Troubleshooting and health checks
- Next steps and recommendations

---

## Project overview

This repository contains multiple microservices that collaborate to accept orders, process payments, prepare food, handle delivery and notify users. The services are separate Spring Boot projects under the workspace root. Inter-service communication is event-driven using Kafka topics.

The services present here are:
- `order-service-main` — receives HTTP order requests and publishes `order-created` events.
- `order-processing-service-main` — consumes `order-created` and `payment-completed`, publishes `order-processed` to hand off to Food Service.
- `food-service-main` — consumes `order-processed`, simulates food preparation and publishes `order-prepared`.
- `payment-service-main` — listens for `order-created` events and allows manual acknowledgement, publishing `payment-completed` or `payment-failed`.
- `delivery-service-main` — listens for `order-prepared` and `payment-completed`, publishes `order-ready-for-delivery` and `order-delivered`; also exposes a manual delivery endpoint.
- `notification-service-main` — listens for lifecycle events to produce (simulated) notifications.

Each service folder contains a `Dockerfile`, a Maven wrapper (`mvnw`, `mvnw.cmd`) and Spring Boot app code.

---

## Technology stack and versions
- Java: 21 (project property `java.version` = 21)
- Spring Boot: 3.5.7
- Build: Maven (Maven wrapper included)
- OpenAPI / Swagger: springdoc-openapi (starter) for services with HTTP endpoints
- Messaging: Apache Kafka (Configuration done in application.yml & env properties)

---

## Configuration & environment

Each service has `src/main/resources/application.yml` and an `env.properties` file imported into `application.yml`. Important configuration values:

- `server.port` — the HTTP port used by each service (defaults shown below in Services & Ports)
- Kafka bootstrap server: configured via `BOOTSTRAP_SERVER` in `env.properties` (or environment variables)
- Kafka consumer group ID: configured via `GROUP_ID` in `env.properties`

Default example (found in `*/src/main/resources/env.properties` files):

```
BOOTSTRAP_SERVER=ec2-13-201-72-156.ap-south-1.compute.amazonaws.com:9092
GROUP_ID=<service-specific-group>
```

You can override these values by editing `env.properties` for each service or setting environment variables when running.

---

## Kafka topics mapping

High-level topic map used across services:

- `order-created` — produced by `order-service`; consumed by `order-processing` and `payment-service`.
- `order-processed` — produced by `order-processing`; consumed by `food-service`.
- `order-prepared` — produced by `food-service`; consumed by `delivery-service`.
- `payment-completed` — produced by `payment-service`; consumed by `delivery-service` and `notification-service`.
- `payment-failed` — produced by `payment-service` when manual acknowledgement not found.
- `order-ready-for-delivery` — produced by `delivery-service` to indicate order is ready.
- `order-delivered` — produced by `delivery-service` when order delivery is complete.

(Concrete topic names are defined inside each service's `KafkaTopics` class.)

---

## Services & ports

The following ports are configured in the service `application.yml` files in the repository:

- `order-service-main` — default `8080`
- `payment-service-main` — default `8081`
- `order-processing-service-main` — default `8082`
- `food-service-main` — default `8083`
- `delivery-service-main` — default `8084`
- `notification-service-main` — default `8085`

You can change ports in `application.yml` or by passing `--server.port=<port>` at startup.

---

## HTTP endpoints (summary)

Services that expose HTTP endpoints and example API calls:

1) Order Service (`order-service-main` - port 8080)
- POST /api/order
  - Accepts JSON OrderDto and publishes `order-created` to Kafka.
  - Example JSON payload:

```json
{
  "orderId": "order-123",
  "userId": "user-1",
  "address": "123 Main St",
  "food": {
    "type": "pizza",
    "name": "Margherita",
    "toppings": ["cheese", "basil"],
    "quantity": 1,
    "price": 299
  }
}
```

2) Payment Service (`payment-service-main` - port 8080 by default)
- POST /api/payment/ack/{orderId}
  - Manually acknowledge a pending payment. On success the service publishes `payment-completed`.
  - Example: `POST /api/payment/ack/order-123`

3) Delivery Service (`delivery-service-main` - port 8084)
- POST /api/delivery/{orderId}/deliver
  - Manually trigger delivery for an order.
  - Example: `POST /api/delivery/order-123/deliver`

Swagger (OpenAPI) is enabled for services that expose HTTP controllers.

---

## Swagger / OpenAPI

OpenAPI/Swagger UI has been added to services with HTTP endpoints (order, payment, delivery). When a service is running you can access:

- `/v3/api-docs` — raw OpenAPI JSON
- `/swagger-ui.html` or `/swagger-ui/index.html` — interactive Swagger UI

Example (order service):

```
http://localhost:8080/swagger-ui.html
```

---

## How to build & run (local / development)

Prerequisites on your machine:
- Java 21 installed (set `JAVA_HOME` accordingly)
- Docker (optional, for containers)
- Kafka cluster (see below)

Build with the included Maven wrapper (Windows):

```bash
# Example for order-service
cd order-service-main
mvnw.cmd -DskipTests package
java -jar target/order-service-0.0.1-SNAPSHOT.jar
```

Repeat for other services or run multiple services on different ports.

Environment variables / overriding Kafka bootstrap:

```bash
# Example override for a local Kafka
set BOOTSTRAP_SERVER=localhost:9092
set GROUP_ID=order-service-group
mvnw.cmd -DskipTests package
java -jar target/order-service-0.0.1-SNAPSHOT.jar
```

---

## Docker: build and run

Each service includes a `Dockerfile` (see service root folder). General flow:

1. Build native jar via Maven

```bash
# from service folder (Windows)
mvnw.cmd -DskipTests package
```

2. Build Docker image

```bash
# replace <service> and <tag> accordingly
docker build -t your-registry/<service>:<tag> .
```

3. Run container (example)

```bash
docker run -d -p 8080:8080 \
  -e BOOTSTRAP_SERVER=your-kafka-host:9092 \
  -e GROUP_ID=order-service-group \
  --name order-service your-registry/order-service:latest
```

Notes:
- When running multiple services locally with Docker, ensure each service maps to a unique host port.
- Pass the Kafka bootstrap server and group ID via environment variables (or bake them into a config file before building the image).

---

## Example CI/CD pipeline (GitHub Actions) — outline
This is for showcasing how the pipeline works.

A recommended pipeline:

1. Build stage
- Checkout code
- For each service: run `mvnw.cmd -DskipTests package` to build jars
- Run unit tests (optional)

2. Build & push container images
- For each service: `docker build` and `docker push` to DockerHub / AWS ECR / other registry

3. Deploy stage (EC2)
- SSH into target EC2 instance(s)
- Pull latest images from registry
- Restart containers using `docker-compose` or `docker run` (with environment variables)

Example GitHub Actions job snippet (conceptual):

```yaml
name: CI
on: [push]
jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
      - name: Build order-service
        working-directory: order-service-main
        run: |
          mvn -B -DskipTests package
      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USER }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - name: Build and push image
        run: |
          docker build -t myorg/order-service:latest order-service-main
          docker push myorg/order-service:latest
```

Deploy to EC2 (high-level):
- Use `ssh` (with secrets-managed private key) to run a small deploy script on the EC2 host that pulls the new images and restarts containers.
- Or use AWS CodeDeploy, ECS/EKS for a more robust approach.

---

## Example EC2 deployment steps (simple)

On the EC2 instance (Linux) with Docker installed:

1. Pull image(s)

```bash
docker pull myorg/order-service:latest
```

2. Stop & remove old container, run new one (example)

```bash
docker stop order-service || true
docker rm order-service || true
docker run -d --restart unless-stopped -p 8080:8080 \
  -e BOOTSTRAP_SERVER=your-kafka-host:9092 \
  -e GROUP_ID=order-service-group \
  --name order-service myorg/order-service:latest
```

3. Ensure security group allows the necessary ports (e.g., 8080, 8082..8085) and any monitoring/health endpoints.

---

## Health checks and monitoring

- Add simple health endpoint (`/actuator/health`) by adding Spring Boot Actuator if you want ready/health checks.
- For production, configure centralized logs (CloudWatch / ELK) and monitoring (Prometheus + Grafana).

---

## Troubleshooting tips

- Kafka connection issues: verify `BOOTSTRAP_SERVER` and networking (security groups, VPC/subnet). Use `kafka-console-consumer` or `kafka-console-producer` to confirm topic connectivity.
- Port conflicts: ensure unique host ports when running multiple services on the same host.
- Serialization/Deserialization errors: check the events' payload schemas and the consumer `trusted-packages` setting (currently `"*"` — consider constraining this for security in production).

---


