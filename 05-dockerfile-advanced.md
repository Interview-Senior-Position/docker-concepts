# Dockerfile advanced

**Navigation:** [Index](README.md) · [← Previous](04-dockerfile-fundamentals.md) · [Next: Build, cache & multi-stage →](06-build-cache-and-multi-stage.md)

---

## `ARG` vs `ENV`

| | `ARG` | `ENV` |
|---|--------|--------|
| **When set** | Build time | Build time **and** persists in running container |
| **Scope** | Build stages (can re-declare) | Image environment |
| **Example** | `--build-arg VERSION=1.2.3` | `ENV PORT=8080` |

```dockerfile
ARG NODE_VERSION=22
FROM node:${NODE_VERSION}-alpine
ARG GIT_HASH=unknown
ENV APP_GIT_HASH=${GIT_HASH}
```

`ARG` values before `FROM` can select the base image; after `FROM`, declare `ARG` again inside the stage if needed.

## `CMD` vs `ENTRYPOINT`

| Pattern | Behavior |
|---------|----------|
| **Only `CMD`** | Default command + args; fully overridable with `docker run ...` |
| **Only `ENTRYPOINT`** | Fixed executable; `docker run` args **append** to it |
| **Both** | `ENTRYPOINT` is executable; `CMD` supplies **default args** (still overridable by `docker run` args) |

```dockerfile
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["postgres"]
```

## Shell form vs exec form

**Exec form** (JSON array): runs without a shell; **PID 1** is the binary; **signal-friendly**.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

**Shell form**: runs via `/bin/sh -c`; PID 1 may be the shell; subtle signal/wrapper issues.

```dockerfile
CMD nginx -g "daemon off;"
```

## User and permissions

```dockerfile
RUN addgroup -S app && adduser -S app -G app
USER app
```

Ensure filesystem ownership matches the runtime user if the app needs write access.

## Conceptual checkpoint

- **Why pin base image tags**: `FROM node:latest` changes over time; builds become non-reproducible.
- **One process per container** (common guidance): one main concern per container simplifies scaling and failure domains — use Compose/K8s for multi-service apps.

---

**Next:** [Build, cache & multi-stage →](06-build-cache-and-multi-stage.md)
