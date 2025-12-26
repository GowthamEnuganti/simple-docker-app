# Simple Docker Application

This is a beginner-friendly Docker project that hosts a static web page using Nginx.

## Tech Stack
- Docker
- Nginx
- HTML
- Ubuntu Linux

## Steps to Run
```bash
docker build -t simple-docker-app .
docker run -d -p 80:80 simple-docker-app
