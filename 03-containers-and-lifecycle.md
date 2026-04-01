# Containers & lifecycle

**Navigation:** [Index](README.md) · [← Previous](02-images-and-layers.md) · [Next: Dockerfile fundamentals →](04-dockerfile-fundamentals.md)

---

## Container lifecycle (simplified)

Common states: **created**, **running**, **paused**, **restarting**, **exited**, **dead** (rare).

```text
docker create  →  created
docker start   →  running
docker stop    →  exited (graceful SIGTERM, then SIGKILL)
docker rm      →  removed
```

`docker run` = `create` + `start`.

## Essential commands

```bash
# Foreground (attach stdout; Ctrl+C sends SIGINT to PID 1 unless detached)
docker run --rm -it alpine:3.20 sh

# Detached daemon-style
docker run -d --name app myimage:1.0

# Override default command (image CMD)
docker run --rm alpine:3.20 echo hello

# Env vars and interactive
docker run -e MY_VAR=value -it myimage:1.0 bash

# Auto-remove after exit (great for one-offs)
docker run --rm nginx:alpine nginx -v

# List all (including stopped)
docker ps -a
```

## Restart policies

```bash
docker run -d --restart unless-stopped myimage:1.0
```

Common `--restart` values: `no`, `always`, `on-failure`, `unless-stopped`.

## PID 1 and signals

The **main process** in the container is **PID 1**. It:

- receives **SIGTERM** on `docker stop` (after a grace period, **SIGKILL**),
- has special signal semantics on Linux (e.g., zombie reaping expectations).

**Improper PID 1** (e.g., shell-only wrappers) can swallow signals or mishandle reaping — use **exec form** in Dockerfiles or a minimal init when needed.

```dockerfile
# Exec form: node becomes PID 1
CMD ["node", "server.js"]
```

## Container filesystem is ephemeral

Files written **inside** the container layer are **lost** when the container is removed — unless you use **volumes** or **bind mounts** (covered later).

## Conceptual checkpoint

- **`docker run` vs `docker exec`**: `run` starts a *new* container; `exec` runs a command *inside an existing* container.

```bash
docker exec -it app sh
```

---

**Next:** [Dockerfile fundamentals →](04-dockerfile-fundamentals.md)
