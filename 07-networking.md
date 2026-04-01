# Networking

**Navigation:** [Index](README.md) · [← Previous](06-build-cache-and-multi-stage.md) · [Next: Volumes & bind mounts →](08-volumes-and-bind-mounts.md)

---

## Default network drivers (conceptual)

| Mode | Use case |
|------|-----------|
| **bridge** | Containers on same host communicate; default for `docker run` |
| **host** | Container shares host network stack (Linux; Docker Desktop behavior differs) |
| **none** | No external networking (loopback only) |
| **overlay** | Multi-host (Swarm); **not** the default for single-host Compose |

## Publishing ports

`-p hostPort:containerPort` sets **NAT** from host to container on **bridge** networks.

```bash
docker run -d -p 8080:80 --name web nginx:alpine
docker run -d -p 127.0.0.1:9000:9000 myapp:1
```

`EXPOSE` in Dockerfile does **not** publish; it documents intent.

## User-defined bridge network (DNS)

Containers on the **same user-defined network** can reach each other by **container name** (embedded DNS).

```bash
docker network create mynet
docker run -d --name db --network mynet postgres:16-alpine
docker run -d --name api --network mynet -e DATABASE_URL=postgres://db:5432/app myapi:1
```

## Compose networking (snippet)

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - frontend
  api:
    build: ./api
    networks:
      - frontend
      - backend
  db:
    image: postgres:16-alpine
    networks:
      - backend

networks:
  frontend: {}
  backend: {}
```

## `host` network mode (Linux caveat)

```bash
docker run --network host nginx:alpine
```

Container uses host IPs/ports directly — **no `-p` mapping**. Security and portability implications.

## Conceptual checkpoint

- **Can two containers on default bridge resolve each other by name?** Default `bridge` lacks automatic service discovery; use a **user-defined** network for name-based DNS.
- **Outbound internet from container**: usually NATed via host; corporate proxies/firewalls still apply.

---

**Next:** [Volumes & bind mounts →](08-volumes-and-bind-mounts.md)
