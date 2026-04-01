# Buildx, context & troubleshooting

**Navigation:** [Index](README.md) · [← Previous](17-conceptual-questions.md)

---

## Docker contexts

A **context** points the CLI at a **daemon** (local socket, remote host, cloud builder).

```bash
docker context ls
docker context create remote --docker "host=ssh://user@host"
docker context use remote
```

Useful for remote builders or **Docker Desktop** vs **remote Linux** without retyping `-H`.

## Buildx (buildkit)

**Buildx** extends `docker build` with **multi-platform** images, advanced caching, and **builders** backed by BuildKit.

```bash
docker buildx create --name mybuilder --use
docker buildx inspect --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:multi --push .
```

For multi-arch, you often **push** to a registry (local daemon stores single-arch by default).

## Bake (`docker buildx bake`)

Declarative builds from HCL/JSON — useful for **many images** in CI with shared args.

```hcl
// docker-bake.hcl (illustrative)
target "api" {
  context = "./api"
  tags    = ["myorg/api:${GIT_COMMIT}"]
}
```

```bash
docker buildx bake
```

## Common failures (symptoms → checks)

| Symptom | What to check |
|---------|----------------|
| `Cannot connect to Docker daemon` | Daemon running? Correct **context**? Permissions to socket? |
| `port is already allocated` | Host port clash; change `-p` or stop conflicting container |
| `no space left on device` | `docker system df`, prune images/volumes/build cache |
| **Permission denied** on bind mount | Host path shares (Desktop), UID/GID mismatch |
| **TLS handshake** errors on push | `docker login`, clock skew, cert/proxy |
| **OCI runtime** errors starting container | Seccomp/AppArmor, bad entrypoint, missing binary in image |
| **Slow builds** | `.dockerignore`, cache-friendly Dockerfile order, BuildKit cache mounts |

## Debug checklist (snippet session)

```bash
docker logs --tail 200 failing
docker inspect failing --format '{{json .State}}' | jq
docker exec -it failing sh    # if still running
docker run --rm -it --entrypoint sh myimage:tag   # override entrypoint locally
```

## Conceptual checkpoint

- **BuildKit secret mount** (build time): avoids `ENV MY_TOKEN` in layers — use `RUN --mount=type=secret` patterns in modern Dockerfiles (see Docker docs for exact syntax on your version).
- **Single-platform vs multi-platform**: CI that builds `arm64` on `amd64` workers uses **QEMU/binfmt** — builds can be slower.

---

**Back to index:** [README.md](README.md) · **Review again:** [Conceptual questions](17-conceptual-questions.md)
