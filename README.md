# Self-Hosted Heritedge Lab

## Overview
This project documents my experience setting up a self-hosted environment to deploy backend services and manage storage.

## Stack Used
- Node.js (backend services)
- MinIO (object storage)
- Nextcloud (backup system)
- Linux server (Ubuntu)
- Manual deployment (later improved with process management)

## System Design
- Backend services run on the server
- MinIO handles object storage
- Nextcloud used for backup and file access
- Services interact over local ports

## Key Learnings
- Managing multiple services on a single server
- Handling service failures and debugging
- Understanding storage systems (object vs file storage)
- Importance of structured deployment

## Limitations
- Initial setup was manual and not fully reproducible
- No containerization yet
- Limited automation

## Future Improvements
- Dockerizing services
- Adding CI/CD
- Reverse proxy with Nginx