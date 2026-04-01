# Health checks & signals

**Navigation:** [Index](README.md) · [← Previous](13-security-and-secrets.md) · [Next: Orchestration overview →](15-orchestration-overview.md)

---

## `HEALTHCHECK` in Dockerfile

Declares how the platform should probe **liveness** of the main process/service.

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1
```

Compose can override:

```yaml
services:
  api:
    image: myapi:1
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 20s
```

## `docker ps` health column

Shows `healthy`, `unhealthy`, or `starting` when a healthcheck is defined.

## Graceful shutdown (`docker stop`)

1. Sends **SIGTERM** to PID 1.
2. Waits **grace period** (default **10 seconds**).
3. Sends **SIGKILL** if still running.

```bash
docker stop -t 30 web
```

Apps should handle **SIGTERM**: finish in-flight requests, flush buffers, close DB pools.

## Init systems

Tini / dumb-init help reap zombies when PID 1 cannot. Official images sometimes embed them.

```dockerfile
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "server.js"]
```

## Conceptual checkpoint

- **Health vs readiness**: **liveness** = is the process fundamentally broken? **readiness** = can it accept traffic? (Kubernetes separates these; Docker healthcheck is closer to a single probe — design your endpoint accordingly.)
- **Flappy healthchecks**: aggressive intervals + slow-start apps → false `unhealthy`; tune `start_period`.

---

**Next:** [Orchestration overview →](15-orchestration-overview.md)
