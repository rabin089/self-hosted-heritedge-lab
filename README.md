## Overview

This project documents a self-hosted DevOps environment running multiple containerized backend services and infrastructure components on a single Ubuntu server using Docker and Cloudflare Tunnel.

The system is designed to simulate a production-like multi-service cloud architecture with isolated services, external domain routing, and centralized monitoring.

---

## Architecture

### High-Level Flow

Internet → Cloudflare DNS → Cloudflare Tunnel → Ubuntu Server → Docker Containers → Services

---

## Services Running

### Backend Services
- HeritEdge API (FastAPI)
- Jigyasa Backend Service

### Data Layer
- PostgreSQL (multiple isolated instances per service)
- Redis (caching layer)

### Storage Layer
- MinIO (S3-compatible object storage)
- Nextcloud (file storage and backup system)

### Observability
- Uptime Kuma (service monitoring)
- Watchtower (automated container updates)

---

## External Access Mapping

| Domain | Service | Internal Port |
|--------|--------|--------------|
| api-heritage.rabindulal.com.np | HeritEdge API | 8000 |
| api-jigyasa.rabindulal.com.np | Jigyasa API | 3000 |
| cloud.rabindulal.com.np | Nextcloud | 8080 |
| s3.rabindulal.com.np | MinIO API | 9000 |
| minio-console.rabindulal.com.np | MinIO Console | 9001 |
| status.rabindulal.com.np | Uptime Kuma | 3001 |

---

## Key Engineering Concepts Learned

- Container isolation and service separation
- Port-based service exposure and routing
- Managing multi-database environments
- Reverse proxy routing using Cloudflare Tunnel
- Debugging container lifecycle issues (restart loops, config failures)
- Infrastructure troubleshooting in a non-orchestrated environment

---

## Challenges Faced

- Misconfigured container restart loops
- Dependency handling between services (DB, cache, storage)
- Managing multiple PostgreSQL instances
- Lack of orchestration layer (no Kubernetes / full Compose control)
- Debugging deployment vs runtime mismatch issues

---

## Current Limitations

- No centralized orchestration system (partial manual Docker management)
- Port-based service exposure instead of service discovery
- No CI/CD pipeline for automated deployments
- Redundant services (multiple database/cache instances)
- No centralized logging or metrics aggregation

---

## Future Improvements

- Refactor into a unified Docker Compose architecture
- Introduce API gateway (Nginx / Traefik)
- Implement CI/CD pipeline (GitHub Actions + Docker Hub)
- Centralized logging (Loki / ELK stack)
- Monitoring upgrade (Prometheus + Grafana)
- Migration toward Kubernetes-based orchestration

---

## Key Takeaway

This project demonstrates practical experience in building and managing a multi-service self-hosted cloud infrastructure, focusing on real-world deployment, debugging, and system integration challenges rather than theoretical setups.