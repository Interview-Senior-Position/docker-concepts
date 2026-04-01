# Build, cache & multi-stage

**Navigation:** [Index](README.md) · [← Previous](05-dockerfile-advanced.md) · [Next: Networking →](07-networking.md)

---

## `docker build` and build context

The **build context** is the directory (or URL) sent to the daemon. `COPY`/`ADD` can only see files **inside** the context.

```bash
docker build -t app:1.0 .
docker buildx build --platform linux/amd64,linux/arm64 -t app:multi .
```

**BuildKit** (modern builder) enables richer features: cache mounts, secrets, improved parallelization.

## Layer caching rules (intuition)

Order Dockerfile instructions from **least changing** to **most changing**:

```dockerfile
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
```

If only app source changes, dependency install layers **cache-hit**.

## Multi-stage builds

Use an intermediate “builder” stage with compilers/toolchains, then **copy artifacts** into a small final stage.

```dockerfile
# Build stage
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /bin/server .

# Runtime stage
FROM alpine:3.20
RUN adduser -D appuser
WORKDIR /home/appuser
COPY --from=builder /bin/server ./server
USER appuser
ENTRYPOINT ["./server"]
```

Build a specific stage:

```bash
docker build --target builder -t app:builder .
```

## Cache busting (snippet)

```dockerfile
ARG CACHEBUST=1
RUN git clone https://example.com/repo.git
```

Or rely on content changes (preferred): copy a lockfile first, then source.

## Build arguments in Compose (snippet)

```yaml
services:
  api:
    build:
      context: ./api
      args:
        GIT_COMMIT: "${GIT_COMMIT}"
```

## Conceptual checkpoint

- **Why multi-stage**: tiny production images without compilers, dev deps, or `.git`.
- **Why order matters**: cache invalidates **all subsequent** layers after a miss.

---

**Next:** [Networking →](07-networking.md)
