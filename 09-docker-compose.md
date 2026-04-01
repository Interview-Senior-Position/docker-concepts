# Docker Compose

**Navigation:** [Index](README.md) · [← Previous](08-volumes-and-bind-mounts.md) · [Next: Registry & distribution →](10-registry-and-distribution.md)

---

## What is Compose?

**Docker Compose** declares **multi-container apps** in YAML (`compose.yaml` or legacy `docker-compose.yml`) and runs them with `docker compose up`. It handles networks, volumes, dependencies, env files, scaling (Swarm-style scaling is limited vs Kubernetes).

## Minimal `compose.yaml`

```yaml
name: demo

services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    depends_on:
      - api
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    environment:
      - REDIS_URL=redis://cache:6379
    develop:
      watch: []  # optional: Compose Watch (v2+) for dev workflows
    depends_on:
      - cache
  cache:
    image: redis:7-alpine

networks: {}
```

## Common directives

| Key | Role |
|-----|------|
| `build` | Build image from Dockerfile |
| `image` | Pull/use prebuilt image |
| `ports` | Publish ports |
| `volumes` | Named volumes / bind mounts |
| `environment` / `env_file` | Config injection |
| `depends_on` | Start order hint (**not** full health gating without tooling) |
| `profiles` | Enable subsets (`docker compose --profile dev up`) |

## Profiles (snippet)

```yaml
services:
  adminer:
    image: adminer
    profiles: ["tools"]
    ports: ["8081:8080"]
```

```bash
docker compose --profile tools up
```

## Override files

```bash
docker compose -f compose.yaml -f compose.override.yaml up
```

Use for local developer machines without editing the base file.

## Conceptual checkpoint

- **`depends_on` vs readiness**: Compose starts containers in dependency order but does **not** wait for `postgres` to accept connections unless you add **healthchecks** + `depends_on: condition: service_healthy` (Compose v2+ feature where available).
- **One Compose per repo** vs multiple stacks: split when teams/deploy boundaries differ.

---

**Next:** [Registry & distribution →](10-registry-and-distribution.md)
