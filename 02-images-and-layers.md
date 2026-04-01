# Images & layers

**Navigation:** [Index](README.md) · [← Previous](01-introduction-and-architecture.md) · [Next: Containers & lifecycle →](03-containers-and-lifecycle.md)

---

## What is an image?

A **Docker image** is an ordered stack of **read-only layers** plus **metadata** (environment defaults, exposed ports, command, etc.). Each layer is the filesystem **delta** produced by a Dockerfile instruction (or by committing container changes — less common in modern workflows).

## Layers and copy-on-write

- Images are **immutable** at rest: you don’t edit a layer “in place”; new layers record changes.
- When you **run** a container, Docker adds a **writable container layer** on top. Writes to the container filesystem go here (copy-on-write when modifying files from lower layers).

```text
[ container writable layer ]  ← new/changed files here
[ image layer N              ]
[ ...                        ]
[ image layer 1              ]
[ base layer                 ]
```

## Tags, digests, and IDs

- **Tag**: human-readable label (`nginx:1.27-alpine`). Tags can **move** when publishers update them.
- **Digest**: content-addressable **SHA256** of the image manifest (`nginx@sha256:abc...`). **Immutable** reference.
- **Image ID**: shortened hash of the **image config** (what `docker images` shows).

**Best practice:** pin by **digest** in production manifests for reproducibility.

```bash
docker pull nginx@sha256:0123456789abcdef...

docker images --digests
```

## Building vs pulling

```bash
# List local images
docker images

# Remove unused images
docker image prune

# Save/load (air-gapped or manual transfer)
docker save -o nginx.tar nginx:1.27-alpine
docker load -i nginx.tar
```

## Dockerfile creates layers (preview)

Each `RUN`, `COPY`, and `ADD` typically produces a new layer (implementation details can vary slightly by BuildKit optimizations, but the mental model holds).

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache curl
COPY app.sh /app/app.sh
```

Here: base layer + `RUN` layer + `COPY` layer.

## Conceptual checkpoint

- **Why smaller images matter**: less transfer time, faster deploys, smaller attack surface.
- **Why layer caching matters**: faster rebuilds when only later Dockerfile lines change.

---

**Next:** [Containers & lifecycle →](03-containers-and-lifecycle.md)
