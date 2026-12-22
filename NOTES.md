# Docker Practice Lab — Quick Notes

## 1. Everyday Commands
```bash
docker build -t my-app:v1 .     # Build image from Dockerfile
docker run -d -p 8080:80 my-app:v1  # Run detached with port mapping
docker ps                       # List running containers
docker logs -f <container>      # Stream logs
docker exec -it <container> sh  # Open shell inside container
docker rm -f <container>        # Stop & remove container
```

## 2. Dockerfile Tips
- Start with slim/alpine images for smaller size & attack surface.
- Copy dependency files before app source code to leverage **layer caching**.
- Always include a `.dockerignore` file (exclude `.git`, `node_modules`, `.env`, caches).
- Run containers as a **non-root user** in production.

> Ready for full **multi-stage Dockerfile + Kubernetes Kustomize Dev/Prod environments**?  
> Check out [**`docker-kubernetes-devops-lab`**](https://github.com/vijaykumarbihar-glitch/docker-kubernetes-devops-lab).