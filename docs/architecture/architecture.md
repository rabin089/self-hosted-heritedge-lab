# System Architecture

## Overview

This system is a self-hosted multi-service cloud environment running on a single Ubuntu server using Docker and exposed securely via Cloudflare Tunnel.

---

## Architecture Flow

Internet → Cloudflare DNS → Cloudflare Tunnel → Ubuntu Server → Docker Containers → Services

---

## Service Layers

### 1. Edge Layer
- Cloudflare DNS
- Cloudflare Tunnel (secure ingress, no public IP exposure)

---

### 2. Application Layer
- HeritEdge API (FastAPI - port 8000)
- Jigyasa API (Backend service - port 3000)

---

### 3. Data Layer
- PostgreSQL (multiple isolated instances)
- Redis (caching layer)

---

### 4. Storage Layer
- MinIO (S3-compatible storage - port 9000)
- MinIO Console (port 9001)

---

### 5. Monitoring Layer
- Uptime Kuma (service monitoring - port 3001)

---

### 6. Host Layer
- Ubuntu Server
- Docker Engine
- Docker Compose (partial usage)

---

## Routing (Cloudflare Tunnel)

- api-heritage.domain → localhost:8000
- api-jigyasa.domain → localhost:3000
- s3.domain → localhost:9000
- minio-console.domain → localhost:9001
- status.domain → localhost:3001