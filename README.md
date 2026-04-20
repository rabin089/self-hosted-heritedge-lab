## Overview

This project documents my self-hosted DevOps environment where I deployed multiple backend services and supporting infrastructure using Docker.

## Services Running

- Backend APIs (HeritEdge, Jigyasa)
- PostgreSQL (multiple instances for different services)
- Redis (caching)
- MinIO (object storage)
- Nextcloud (file storage & backup)
- Uptime Kuma (monitoring)
- Watchtower (auto container updates)

## Key Learning

Managing multiple containers helped me understand:
- Service isolation
- Port management
- Dependency handling (DB, cache, storage)
- Monitoring and uptime tracking

## Challenges Faced

- Container restart issues (misconfiguration)
- Managing multiple database instances
- Lack of centralized orchestration
- Debugging failing containers

## Current Limitations

- No unified docker-compose setup
- Some containers restarting due to config issues
- Redundant services (multiple Redis/Postgres)

## Future Improvements

- Refactor into a clean docker-compose architecture
- Remove redundant containers
- Add reverse proxy (Nginx)
- Improve monitoring and logging