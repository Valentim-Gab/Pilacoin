<div align="center">

# Pilacoin

**Miner, validator and wallet for an academic cryptocurrency, with a Spring Boot API and a real-time Next.js interface.**

[Português](README.md) | English

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## About

**Pilacoin** is a cryptocurrency created for teaching purposes in the **Internet Systems program at UFSM** (Federal University of Santa Maria, Brazil, 2023). Each student builds their own system, which connects to a **shared class server through RabbitMQ** to take part in the network: mining coins, validating classmates' work, mining blocks and transferring coins between users.

This repository contains my complete implementation, split into two parts:

- **`pilacoin/`**: a **Spring Boot** API that mines and validates *pilacoins* and blocks using *proof-of-work*, signs everything with **RSA**, talks to the server through **AMQP queues** and stores coins in **PostgreSQL**.
- **`pilacoin-wallet/`**: a **Next.js** web wallet that shows the balance, lists coins, allows transfers and displays the **mining log live** through **WebSocket (STOMP)**.

The goal of the course was to apply design patterns (MVC, Repository/DAO, Singleton…) to a real distributed application involving concurrency, messaging and cryptography.

## Features

- **Pilacoin mining**: generates random 256-bit *nonces* until the coin's SHA-256 hash falls below the network's current difficulty.
- **Pilacoin validation**: consumes coins mined by other students, checks the hash, **signs the validation with RSA** and publishes the result.
- **Block mining and validation**: the same *proof-of-work* process applied to chain blocks, linked by the previous block's *nonce*.
- **Persistent RSA key pair**: generated on first run and reused to sign and identify the user on the network.
- **Server synchronization**: periodically queries the user's coins and updates their status in the database.
- **Transfer** of Pilacoins to other users on the network.
- **Real-time dashboard**: four live consoles in the wallet (coin and block mining/validation) and a balance refreshed every 5 seconds.
- **Full Docker environment**: API, wallet and database start with a single `docker compose up`.

## Architecture

```mermaid
flowchart LR
    subgraph Local["My system"]
        W["Wallet<br/>Next.js 14"]
        A["API<br/>Spring Boot 3"]
        D[("PostgreSQL")]
    end
    S[("Class RabbitMQ<br/>server")]

    W -- "REST (fetch)" --> A
    A -- "WebSocket / STOMP<br/>logs and balance" --> W
    A -- "JPA / Hibernate" --> D
    A <-- "AMQP<br/>difficulty, coins, blocks,<br/>queries and transfers" --> S
```

**Mining flow:**

1. The server publishes the current **difficulty** on the `dificuldade` queue.
2. A dedicated *thread* generates *nonces* until the coin's hash is lower than the difficulty.
3. The mined coin goes to the `pila-minerado` queue, where other students validate it.
4. Signed validations go back to the server, and the coin starts counting toward the balance, which is synced to the database and pushed to the wallet over WebSocket.

## Tech stack

### Backend (`pilacoin/`)

| Technology | Used for |
| --- | --- |
| **Java 17** + **Spring Boot 3.1** | API foundation and dependency injection |
| **Spring AMQP (RabbitMQ)** | `@RabbitListener` and `RabbitTemplate` for the network's 12 queues (difficulty, mining, validation, blocks, queries, transfers, reports) |
| **Spring WebSocket (STOMP)** | Pushing mining logs and balance to the wallet in real time |
| **Spring Data JPA** + **PostgreSQL** | Persisting coins and users |
| **Spring Security** | CORS configuration and access rules for the wallet's endpoints |
| **Java Cryptography (RSA + SHA-256)** | Key pair generation, coin hashing and validation signatures |
| **Threads** | Continuous mining, server sync and balance updates running in parallel |
| **Jackson** | Serializing the JSON messages exchanged with the server |
| **Lombok** | Less *boilerplate* in models (`@Builder`, `@Data`) |

### Frontend (`pilacoin-wallet/`)

| Technology | Used for |
| --- | --- |
| **Next.js 14 (App Router)** + **React 18** + **TypeScript** | Wallet structure and dynamic routes (`/pilacoin/[nonce]`) |
| **@stomp/stompjs** | WebSocket connection to the API for the live consoles and balance |
| **Tailwind CSS** + **Sass** | Styling and responsiveness |
| **shadcn/ui (Radix UI)** | Table, forms, buttons and dialogs |
| **React Hook Form** + **Zod** | User form with validation |
| **Iconify** + **Lucide** | Icons |

### Infrastructure

| Technology | Used for |
| --- | --- |
| **Docker** + **Docker Compose** | Containers for the API, the wallet and PostgreSQL |
| **Oracle Cloud (Ubuntu VM)** | Hosting during the course |

## Technical highlights

- **Proof-of-work in practice**: the mining loop generates random 256-bit numbers and compares the SHA-256 hash of the coin's JSON with the difficulty received in hexadecimal (`BigInteger`).
- **Digital signatures**: validations are signed with the user's RSA private key, and the public key identifies who mined and who validated.
- **Concurrency**: coin mining, block mining, server sync and balance updates run on independent *threads* without blocking the API.
- **Event-driven system**: all communication with the network is asynchronous, through queues, and the system forwards messages it shouldn't process (such as coins it mined itself).
- **End-to-end real time**: from the backend's `RabbitListener` to the console on screen, every mining event reaches the browser via STOMP.

## Project structure

```
pilacoin/
├── docker-compose.yaml        # Wallet + API + PostgreSQL
├── pilacoin/                  # Spring Boot API
│   ├── pom.xml
│   ├── Dockerfile
│   └── src/main/java/br/ufsm/csi/pilacoin/
│       ├── controller/        # REST endpoints (/pilacoin, /user)
│       ├── service/           # Mining, validation, blocks, transfers, sync
│       ├── web/               # WebSocket configuration and messaging
│       ├── model/             # JPA entities and network JSONs
│       ├── repository/        # Spring Data
│       ├── security/          # CORS and access rules
│       └── utils/             # Cryptography (RSA, SHA-256) and helpers
└── pilacoin-wallet/           # Next.js wallet
    ├── Dockerfile
    └── src/
        ├── app/               # Pages: home, trade, pilacoin/[nonce], account
        ├── components/        # Live miner, cards, forms, UI (shadcn)
        ├── services/          # API calls
        └── interfaces/        # TypeScript types
```

## Getting started

### Prerequisites

- [Docker](https://www.docker.com/) and Docker Compose
- Access to a RabbitMQ server implementing the Pilacoin protocol (the course's server)

### 1. Configure the connection

Fill in the RabbitMQ and database host and credentials in `pilacoin/src/main/resources/application.properties`, and the API URL in `pilacoin-wallet/.env` (see `.env.example`):

```env
API_URL="http://localhost:8080"
```

### 2. Start everything with Docker

```bash
docker compose up --build
```

| Service | Address |
| --- | --- |
| Wallet | http://localhost:3044 |
| API | http://localhost:8081 |
| PostgreSQL | localhost:5433 |

### Running without Docker

```bash
# API
cd pilacoin
./mvnw spring-boot:run

# Wallet
cd pilacoin-wallet
pnpm install
pnpm dev
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/valentim-gab/)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github)](https://github.com/Valentim-Gab)
