# Docker Volumes & Environment Variables

## What I Built
Demonstrated Docker volumes for data persistence 
and environment variables for container configuration.

## Tools Used
- Docker Desktop
- Git Bash
- Nginx (base image)

## Part 1: Docker Volumes

### What is a Volume?
A Docker volume stores data outside the container.
Data survives even when the container is deleted.

### Commands Used
docker volume create devops-data
docker run -d --name volume-container \
  -v devops-data:/usr/share/nginx/html -p 8080:80 nginx
docker stop volume-container
docker rm volume-container
docker run -d --name new-volume-container \
  -v devops-data:/usr/share/nginx/html -p 8080:80 nginx

### Key Result
Data written to the volume survived container 
deletion — confirmed at http://localhost:8080

## Part 2: Environment Variables

### What are Environment Variables?
A way to pass configuration into containers 
at runtime without hardcoding values in the image.
Used for passwords, API keys, ports and settings.

### Commands Used
docker run -d --name env-container \
  -e MY_NAME="Riliwan Arowolo" \
  -e MY_ROLE="DevOps Engineer" \
  -e MY_STACK="AWS Docker Linux" \
  -p 8081:80 nginx
docker exec env-container env

### Key Result
MY_NAME, MY_ROLE and MY_STACK confirmed 
inside the container using docker exec env

## Key Lessons
- Without volume: data dies when container dies
- With volume: data survives forever
- Environment variables = config without hardcoding
- Used in AWS ECS, Kubernetes and Docker Compose

## DevOps Connection
AWS ECS passes database passwords and API keys 
as environment variables to containers — 
same concept practiced here locally.
