# Resource limits

**Navigation:** [Index](README.md) · [← Previous](11-cli-inspect-and-debugging.md) · [Next: Security & secrets →](13-security-and-secrets.md)

---

## cgroups (conceptual)

Linux **cgroups** cap CPU, memory, I/O, etc. Docker wires container limits into cgroups v1/v2 depending on host configuration.

## Memory

```bash
docker run -m 512m --memory-swap 512m stress:test
```

`--memory-swap` semantics: when set equal to `-m`, swap is effectively disabled for that limit configuration pattern (verify docs for your exact workload).

**OOM:** exceeding hard memory limits triggers kernel OOM killer → container may exit **137**.

## CPU

```bash
# Share weight (relative)
docker run --cpu-shares 1024 myapp:1

# Hard cap (fractional CPUs)
docker run --cpus="1.5" myapp:1

# Pin to specific CPUs
docker run --cpuset-cpus="0,1" myapp:1
```

## Compose (snippet)

```yaml
services:
  api:
    image: myapi:1
    deploy:    # ignored by plain `docker compose` on single host in some versions;
               # use top-level mem_limit/cpus where supported
      resources:
        limits:
          cpus: "0.50"
          memory: 512M
```

For portable Compose limits on Docker Desktop, check current Compose spec for `mem_limit` / `cpus` at the service level.

```yaml
services:
  api:
    image: myapi:1
    mem_limit: 512m
    cpus: 0.5
```

## Pids limit

```bash
docker run --pids-limit 100 myapp:1
```

## `ulimits`

```bash
docker run --ulimit nofile=1024:2048 myapp:1
```

## Conceptual checkpoint

- **Soft vs hard ulimits**: container may raise usage up to **hard** ceiling depending on process capabilities.
- **No limits** → noisy neighbor risk on shared hosts.

---

**Next:** [Security & secrets →](13-security-and-secrets.md)
