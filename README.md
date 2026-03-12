# Docker Basics + Sample Container

This project demonstrates Docker fundamentals with a minimal Flask app.

## What Docker does
- Packages app code + dependencies into an image
- Runs isolated, reproducible containers from that image
- Keeps setup consistent across machines

## Project files
- `app.py`: sample web app
- `requirements.txt`: Python dependencies
- `Dockerfile`: image build instructions
- `.dockerignore`: files excluded from Docker build context

## Build and run
```bash
docker build -t docker-basics-sample .
docker run --name docker-basics-container -p 5000:5000 docker-basics-sample
```

Open: http://localhost:5000

## Useful commands
```bash
# List running containers
docker ps

# Stop container
docker stop docker-basics-container

# Remove container
docker rm docker-basics-container

# List local images
docker images
```

## Share with group
You can share either:
1. This setup section with commands above, or
2. A repo link after pushing this folder:

```bash
git init
git add .
git commit -m "Add Docker basics sample app"
# then push to your GitHub repo and share the URL
```