# Registry & distribution

**Navigation:** [Index](README.md) · [← Previous](09-docker-compose.md) · [Next: CLI, inspect & debugging →](11-cli-inspect-and-debugging.md)

---

## Image registries

A **registry** stores image **manifests** + **layers** (often backed by object storage). **Docker Hub** is the default public registry; many orgs use **Harbor**, **ECR**, **GCR**, **GHCR**, **Azure ACR**, etc.

## Login, tag, push, pull

```bash
docker login registry.example.com

docker tag myapp:1.0 registry.example.com/team/myapp:1.0
docker push registry.example.com/team/myapp:1.0

docker pull registry.example.com/team/myapp@sha256:deadbeef...
```

## Image names (conceptual)

`[registry/]namespace/name[:tag|@digest]`

Examples:

- `nginx:1.27-alpine` → implicit `docker.io/library/nginx`
- `myorg/api:1.4.0` → `docker.io/myorg/api` (if default registry)

## Content trust (overview)

**Docker Content Trust** / **Notary** signs images so clients verify publishers. Many enterprises instead rely on **admission controllers** (Kubernetes), **image scanners**, and **digest pinning**.

## Private registry TLS

Use HTTPS with valid certs or configure daemon **insecure registries** only in controlled lab settings.

## Conceptual checkpoint

- **Immutable deployments**: deploy by **digest**, not floating `:latest`.
- **Layer deduplication**: pushing shares layers already in registry (faster incremental pushes).

---

**Next:** [CLI, inspect & debugging →](11-cli-inspect-and-debugging.md)
