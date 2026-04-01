# Best practices & patterns

**Navigation:** [Index](README.md) · [← Previous](15-orchestration-overview.md) · [Next: Conceptual questions →](17-conceptual-questions.md)

---

## Image design

- **Small bases**: `alpine`, `distroless`, `slim` variants — fewer CVEs, faster pulls.
- **Pin versions**: `FROM node:22.11.0-alpine` over `latest`.
- **Single concern** per image; compose orchestrates side services.

## Dockerfile hygiene

```dockerfile
# Combine apt/apk steps; clean caches in same RUN to keep layers thin
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
 && rm -rf /var/lib/apt/lists/*
```

- Use **`.dockerignore`** aggressively.
- Prefer **`COPY`** over **`ADD`** unless you need extras.
- Use **exec-form** `CMD`/`ENTRYPOINT` for clean signals.

## Runtime

- Run as **non-root**; read-only root + tmpfs where feasible.
- **Resource limits** in prod; **healthchecks** that reflect real dependencies.
- **Structured logging** to stdout/stderr for log collectors.

## Dev vs prod

| Concern | Dev | Prod |
|---------|-----|------|
| Bind mounts | Mount source for hot reload | Avoid unless needed |
| Tags | convenient `:dev` | **digest-pinned** |
| Secrets | local `.env` (gitignored) | orchestrator secret store |

## Twelve-factor (Docker angle)

**Config** via environment; **state** in backing services (DB, cache); **processes** exported as one runnable container command.

## Anti-patterns (quick list)

- Storing secrets in image layers.
- `docker.sock` mounted into untrusted containers.
- Running many unrelated daemons in one container “because it's easier”.
- `:latest` in production without automation to roll forward/back safely.

## Conceptual checkpoint

- **Cache + security**: multi-stage builds discard build secrets **only if** they never land in final layers — avoid `RUN` with secrets in retained stages.

---

**Next:** [Conceptual questions →](17-conceptual-questions.md)
