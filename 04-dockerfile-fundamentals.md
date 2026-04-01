# Dockerfile fundamentals

**Navigation:** [Index](README.md) · [← Previous](03-containers-and-lifecycle.md) · [Next: Dockerfile advanced →](05-dockerfile-advanced.md)

---

## What is a Dockerfile?

A **Dockerfile** is a text recipe that `docker build` uses to produce an image: base image + ordered instructions.

**Typical location:** `Dockerfile` in build context root (name is conventional; can override with `-f`).

```bash
docker build -t myapp:1.0 .
docker build -f docker/Dockerfile.prod -t myapp:prod ..
```

## Core instructions

| Instruction | Role |
|-------------|------|
| `FROM` | Base image; starts a new build stage |
| `WORKDIR` | Sets working directory for subsequent instructions |
| `RUN` | Execute command at build time; creates a layer |
| `COPY` | Copy files from build context into image (preferred over `ADD` for plain files) |
| `ADD` | Like `COPY` + tar auto-extract and URL fetch (use sparingly) |
| `ENV` | Set environment variable in image |
| `EXPOSE` | **Documentation** of intended ports (does not publish by itself) |
| `USER` | Run subsequent `RUN`/`CMD` as non-root user |
| `VOLUME` | Declare mount point (anonymous volume behavior if not overridden at run) |

## Minimal examples

```dockerfile
# Node.js API (illustrative)
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV NODE_ENV=production
EXPOSE 3000
USER node
CMD ["node", "index.js"]
```

```dockerfile
# Python app (illustrative)
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PYTHONUNBUFFERED=1
CMD ["python", "-m", "http.server", "8000"]
```

## `.dockerignore`

Exclude files from build context (faster builds, fewer secrets leaked):

```gitignore
.git
node_modules
__pycache__
*.log
.env
```

## Conceptual checkpoint

- **`COPY` vs `ADD`**: prefer `COPY` unless you need URL/tar features.
- **`EXPOSE` vs `-p`**: `EXPOSE` documents intent; **`docker run -p`** (or Compose `ports:`) actually maps host↔container.

---

**Next:** [Dockerfile advanced →](05-dockerfile-advanced.md)
