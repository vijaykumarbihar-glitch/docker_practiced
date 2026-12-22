# Docker — Basic to Advanced Practice Notes

> Quick-to-deep learning guide covering **Container fundamentals**, **Dockerfile optimization**, **Volumes & Networking**, **Production Security**, and **Troubleshooting**.

---

## 🟢 Level 1: BASIC (Containers vs VMs)

| Aspect | Virtual Machine (VM) | Docker Container |
| :--- | :--- | :--- |
| Isolation | Full OS + Hypervisor | Shared Linux Kernel + Namespaces & Cgroups |
| Size | Gigabytes (GB) | Megabytes (MB) |
| Startup Time | Minutes | Milliseconds – Seconds |
| Portability | Heavy disk images | Immutable image runs identically everywhere |

### Essential Commands
```bash
docker build -t myapp:1.0 .
docker run -d --name web -p 8080:80 myapp:1.0
docker ps -a
docker logs -f --tail 50 web
docker exec -it web sh
docker stop web && docker rm web
docker images
```

---

## 🟡 Level 2: INTERMEDIATE (Images, Volumes, Networks & Compose)

### 2.1 Layer Caching Rule
Every `RUN`, `COPY`, `ADD` adds a cached layer. **Copy dependency manifests BEFORE app source code** so changing 1 line of code doesn't reinstall every package!
```dockerfile
# GOOD: dependencies stay cached!
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

### 2.2 Storage Options
- **Named Volume** (`-v pgdata:/var/lib/postgresql/data`): Managed by Docker — best for persistent data.
- **Bind Mount** (`-v $(pwd):/app`): Mirrors host folder directly — best for local live coding.
- **tmpfs Mount**: Stored in RAM only — fast & disappears on stop (ideal with read-only root FS).

### 2.3 Networking Modes
- **User-defined bridge** (`docker network create app-net`): Automatic container DNS (`http://api:8080`)!
- **Default bridge**: Legacy, no automatic DNS name resolution.
- **Host / None**: Direct host stack / complete isolation.

---

## 🔴 Level 3: ADVANCED (Multi-Stage, Hardening & Debugging)

### 3.1 Production Security Checklist
1. **Multi-stage builds** — keep compilers/build tools out of the final runtime image.
2. **Minimal base image** (`slim`, `alpine`, `distroless` / Chainguard).
3. **Non-root `USER`** — never run production processes as UID `0` (root).
4. **Drop Linux capabilities** (`--cap-drop=ALL`) + `--security-opt=no-new-privileges`.
5. **Read-only root filesystem** (`--read-only`).
6. **Scan with Trivy** (`trivy image myapp:1.0 --severity HIGH,CRITICAL`).
7. **Always add `.dockerignore`** (exclude `.git`, `.env`, `*.pem`, `node_modules`).

### 3.2 Debugging Tricks
```bash
docker inspect web --format '{{.State.ExitCode}} {{.State.Error}}'
docker stats --no-stream          # Check CPU/Mem/PID spikes
docker history myapp:1.0          # Find bloated layers
docker system df                  # Inspect disk usage
docker system prune -af --volumes # Reclaim disk (careful: removes unused volumes!)
```

> 🚀 Next step: Practice **hardened multi-stage Docker + Kubernetes Kustomize Dev/Prod environments** in [**`docker-kubernetes-devops-lab`**](https://github.com/vijaykumarbihar-glitch/docker-kubernetes-devops-lab)!