# Jenkins Docker Deployment

This project uses Docker Compose to deploy a Jenkins CI/CD server with Docker-in-Docker (DinD) support, enabling Jenkins to build and manage Docker containers.

## Services Overview

### **jenkins-docker**
- **Image**: `docker:dind`
- **Description**: Docker daemon container running in privileged mode
- **Port**: Exposes Docker API on port 2376
- **Purpose**: Provides a Docker environment for Jenkins to execute Docker commands

### **jenkins-server**
- **Image**: Custom built from local Dockerfile (`jenkins-server`)
- **Version**: `2.538`. This value can be upgraded (recommended)
- **Ports**: 
  - Jenkins UI: `8080`
  - Agent communication: `50000`
- **Features**: 
  - Connects to DinD Docker daemon via environment variables
  - Uses mounted Docker TLS certificates for secure communication

## Prerequisites

- Docker installed on your host machine
- Docker Compose installed
- Sufficient privileges to run Docker in privileged mode

## Quick Start

### 1. Clone this repository or download its contents.
```bash
cd <repository-directory>
```

### 2. Build and start the containers
```bash 
docker-compose up -d --build
```

### 3. Access the Jenkins UI at:
[Access Jenkins UI](http://localhost:8080)


### 4. To get the initial admin password, run:
```bash
docker exec jenkins-server cat /var/jenkins_home/secrets/initialAdminPassword
```

### 5. Complete Jenkins initial setup
- Install recommended plugins
- Create admin user (Recommended)
- Configure your Jenkins instance

## Configuration Details

### **Environment Variables**
- `DOCKER_HOST=tcp://docker:2376` - Jenkins connects to DinD service.
- TLS certificates mounted for secure Docker communication

### **Volumes**
- `jenkins-data` - Persistent storage for Jenkins configuration, jobs, and plugins
- `docker-certs` - Shared Docker certificates between containers

### **Storage**
- Docker daemon uses `overlay2` storage driver
- Data persists across container restarts

## Management Commands

### **Stop services**
```bash
docker compose down
```

### **Restart services**
```bash
docker compose restart
```

### **View Logs**
```bash
docker-compose logs -f
```

## Important Notes

- Security: DinD runs in privileged mode - use in trusted environments only
- Persistence: Jenkins data is preserved in Docker volumes
- TLS: Secure Docker communication with TLS certificates
- Docker-in-Docker: Jenkins can build and run Docker containers seamlessly
