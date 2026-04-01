# Security & secrets

**Navigation:** [Index](README.md) · [← Previous](12-resource-limits.md) · [Next: Health checks & signals →](14-health-checks-and-signals.md)

---

## Isolation building blocks (Linux)

- **Namespaces**: PID, mount, network, IPC, UTS, user (some optional) — **views** of resources.
- **cgroups**: resource limits.
- **Capabilities**: fine-grained privileges (`CAP_NET_BIND_SERVICE`, etc.) vs full root.
- **seccomp**: syscall filter; **AppArmor/SELinux**: MAC profiles (distro-dependent).

## Read-only root filesystem

```bash
docker run --read-only --tmpfs /tmp:rw myapp:1
```

Reduces malware persistence; pair with tmpfs for writable temp paths.

## Non-root users

Prefer `USER` in Dockerfile + correct file ownership. Avoid running as root in production images.

## Secrets (patterns)

**Do not bake secrets into images.** Prefer:

- **Runtime env** from orchestrator secret stores (K8s Secrets — with encryption at rest, RBAC).
- **Docker / Compose secrets** files mounted read-only (`/run/secrets/...`).
- **Cloud parameter stores**.

Compose (snippet — file-based secret bind):

```yaml
services:
  api:
    image: myapi:1
    secrets:
      - db_password
secrets:
  db_password:
    file: ./secrets/db_password.txt
```

App reads `/run/secrets/db_password`; keep file out of Git.

## Rootless Docker (overview)

Rootless mode runs daemon as **unprivileged user** via user namespaces — reduces host compromise blast radius; some features differ (e.g., privileged containers, certain networking).

## Image scanning

Scan for CVEs in CI (`trivy`, `grype`, vendor scanners). **Fix** by upgrading bases and deps.

## Conceptual checkpoint

- **Container breakout**: mis-configured `--privileged`, dangerous mounts (`/`, `docker.sock`), or kernel bugs — defense in depth matters.
- **docker.sock mount**: giving container access host Docker API ≈ root on host.

---

**Next:** [Health checks & signals →](14-health-checks-and-signals.md)
