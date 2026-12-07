# Kirill Kodolov

**Full-Stack Software Engineer (Java / Spring Boot + TypeScript / React)**

I design and build end-to-end web systems — from modular backend architectures and real-time messaging to responsive TypeScript frontends and containerized production deployments.

---

## Tech Stack

- **Backend:** Java 21, Spring Boot, Spring Security (OAuth2 / JWT), Spring Data JPA, WebSocket / STOMP, RabbitMQ
- **Frontend:** TypeScript, React, Next.js, Vite, PWA, Media Source Extensions (MSE)
- **Data & Storage:** PostgreSQL, MariaDB, Redis, S3-compatible Object Storage
- **DevOps & Cloud:** Docker, Linux, Nginx, Ansible, Microsoft Azure, FFmpeg

---

## Featured Projects

### [Kai Music](https://github.com/kirya343/Kai-Music) — Real-Time Collaborative Audio Streaming Platform
*Java 21 · Spring Boot · React · TypeScript · MariaDB · WebSocket/STOMP · FFmpeg · Docker*

End-to-end music streaming service with synchronized multi-user listening rooms, designed, built, and deployed independently.

- **Low-Latency Media Streaming:** Built custom audio delivery pipeline using fragmented MP4, browser Media Source Extensions (MSE), and WebSocket/STOMP.
- **Playback Synchronization:** Implemented server-authoritative state sync across multiple concurrent listeners in shared rooms.
- **Media Processing Pipeline:** Automated audio ingestion, validation, and transcoding via FFmpeg, including a Telegram bot upload integration.
- **Modular Architecture:** Structured backend with strict separation of domain and application layers; shipped frontend as an installable Progressive Web App (PWA).
- **Production Deployment:** Containerized services with Docker behind Nginx reverse proxy on Linux.

---

### [Workswap](https://github.com/kirya343/WorkSwap) — Multi-Service Marketplace Platform
*Java · Spring Boot · Next.js · React · TypeScript · PostgreSQL · Redis · RabbitMQ · S3*

Full-stack marketplace platform built with decoupled services, asynchronous event processing, and multiple frontend clients.

- **Distributed & Multi-Frontend Architecture:** Separated core domain APIs, dedicated authentication service, and distinct frontend applications for different user workflows.
- **Security & Auth:** Implemented centralized authentication and role-based access control using OAuth2 and JWT.
- **Event-Driven & Real-Time Features:** Built real-time user communication over WebSocket/STOMP and decoupled background workflows with RabbitMQ.
- **Data Performance & Storage:** Optimized PostgreSQL queries using DTO projections and Redis caching; integrated S3-compatible storage for media assets.
- **Infrastructure:** Packaged and deployed multi-container environment using Docker.
