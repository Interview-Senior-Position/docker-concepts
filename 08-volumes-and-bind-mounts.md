# Volumes/bind mounts & tmpfs

**Navigation:** [Index](README.md) · [← Previous](07-networking.md) · [Next: Docker Compose →](09-docker-compose.md)

---

## Why storage matters

Container writable layers are **ephemeral**. Persist databases, uploads, logs (sometimes), and dev artifacts using **volumes** or **bind mounts**.

## Named volumes vs bind mounts

| Mechanism | What it is | Typical use |
|-----------|------------|-------------|
| **Named volume** | Docker-managed location on host | DB data, opaque persistent state |
| **Bind mount** | Host path mounted into container | Local dev source code, explicit files |
| **tmpfs** | RAM-backed filesystem | Sensitive temp data, reduce disk churn |

```bash
# Named volume
docker volume create pgdata
docker run -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16-alpine

# Bind mount (Windows/macOS: use Docker Desktop path shares)
docker run -v "E:/Preparation/app:/app" -w /app node:22-alpine npm test

# tmpfs (Linux)
docker run --tmpfs /tmp:rw,noexec,nosuid,size=100m alpine:3.20 sh
```

## Compose (snippet)

```yaml
services:
  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
  dev:
    build: .
    volumes:
      - ./src:/app/src:ro   # read-only bind
    depends_on:
      - db

volumes:
  pgdata:
```

## Permissions (conceptual)

UID/GID inside the container must align with mounted filesystem ownership on the host, or you get permission errors — especially with bind mounts.

## Volume drivers

Default is `local`. Plugins/cloud drivers exist for NFS, cloud disks, etc.

## Conceptual checkpoint

- **Backup strategy**: named volumes live on host; back them up with normal filesystem/db tools (dump, snapshots).
- **Bind mount risk**: container can modify host files — scope read-only mounts when possible.

---

**Next:** [Docker Compose →](09-docker-compose.md)
