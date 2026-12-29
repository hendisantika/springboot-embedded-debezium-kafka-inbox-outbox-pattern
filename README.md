# Saga Distributed Transaction Pattern - Spring Boot + Embedded Debezium + Kafka + Inbox-Outbox Pattern

[![Java CI with Maven](https://github.com/hendisantika/springboot-embedded-debezium-kafka-inbox-outbox-pattern/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/springboot-embedded-debezium-kafka-inbox-outbox-pattern/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-brightgreen?logo=springboot)
![Debezium](https://img.shields.io/badge/Debezium-3.8-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Medium article
link -> [Medium Link](https://medium.com/@htyesilyurt/saga-distributed-transaction-pattern-spring-boot-embedded-debezium-apache-kafka-8d111de0b444).

## Technologies

- `Java 25`
- `Spring Boot 4`
- `Change Data Capture (CDC) with embedded Debezium` (`DebeziumEngine` API)
- `Inbox-Outbox Pattern` (Inbox for exactly-once semantics - Outbox for CDC)
- `Apache Kafka` (data streaming)
- `PostgreSQL` (with `wal_level=logical`)

## Architecture

```
                 ┌──────────────── order-service (:7002) ───────────────┐
 POST /v1/order ─►  orders + order_outbox ──(Debezium CDC)──► Kafka     │
                 └───────────────────────────────────────────────────────┘
                                                    │ order-created
                                                    ▼
                 ┌──────────────── stock-service (:7003) ───────────────┐
                 │  inbox (exactly-once) ─► products ─► product_outbox   │
                 │                   ──(Debezium CDC)──► Kafka           │
                 └───────────────────────────────────────────────────────┘
                                                    │ product-update-successfully /
                                                    │ product-update-fail
                                                    ▼
                  order-service: order_inbox (exactly-once) ─► updates order status
```

| Service         | Port | Description                                          |
|-----------------|------|------------------------------------------------------|
| `order-service` | 7002 | Creates orders and publishes events via the outbox   |
| `stock-service` | 7003 | Consumes order events, updates stock, replies events |
| PostgreSQL      | 5433 | Shared database `saga` (user/password: `saga`)       |
| Kafka           | 29092| Broker reachable from the host                       |
| Kafka UI        | 9001 | http://localhost:9001                                |
| pgAdmin         | 8080 | http://localhost:8080                                |

## Prerequisites

- JDK 25
- Docker & Docker Compose
- Maven 3.9+ (or use the bundled Maven Wrapper `./mvnw`)

## Run the System

Start the infrastructure (PostgreSQL, Kafka, Zookeeper, Kafka UI, pgAdmin) with a single command:

```shell
docker compose up -d
```

#### Starting order-service

```shell
cd order-service
./mvnw clean spring-boot:run
```

#### Starting stock-service

```shell
cd stock-service
./mvnw clean spring-boot:run
```

> **Note:** the Debezium offset file location is configured in each service's `DebeziumConnectorConfig`
> (`offset.storage.file.filename`). Adjust it to a path on your machine.

## Test API

```shell
curl --location 'http://localhost:7002/v1/order' \
--header 'Content-Type: application/json' \
--data '{
    "productId" : 10,
    "totalAmount" : 3000.00,
    "userId" : 99
}'
```

## Build & Test

The `contextLoads` tests need a PostgreSQL instance on `localhost:5433` with logical replication enabled:

```shell
docker compose up -d postgres
cd order-service && ./mvnw -B package
cd ../stock-service && ./mvnw -B package
```

## Continuous Integration

GitHub Actions ([`.github/workflows/maven.yml`](.github/workflows/maven.yml)) runs on every push and pull request
to `main`:

1. Sets up **Temurin JDK 25** with Maven cache.
2. Starts PostgreSQL 16 with `wal_level=logical`.
3. Builds and tests `order-service` and `stock-service`.
4. On push to `main`, submits the Maven dependency graph to GitHub for better Dependabot alerts.

## Dependency Updates

[Dependabot](.github/dependabot.yml) checks weekly (Monday 05:00 Asia/Jakarta) for:

- **Maven** dependencies of both services, grouped into `spring-boot`, `debezium`, `maven-plugins-and-wrapper`
  and `other-dependencies` to reduce PR noise.
- **Docker Compose** images used in `docker-compose.yml`.
- **GitHub Actions** used in the workflows.

PRs are labelled (`dependencies`, `java`, `docker`, `github_actions`) and use conventional commit prefixes
(`chore(deps)`, `chore(docker)`, `ci(deps)`).

## License

This project is licensed under the [MIT License](LICENSE).
