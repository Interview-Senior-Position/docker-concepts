# Docker concepts — study guide

A **Markdown-only** guide to **Docker**: images, containers, networking, storage, Compose, security, operations, and interview-style review. Each topic links forward and backward through the series.

**How to use:** Start with [Introduction & architecture](01-introduction-and-architecture.md), or open any section below.

---

## Contents

| # | Topic | Summary |
|---|--------|---------|
| 1 | [Introduction & architecture](01-introduction-and-architecture.md) | Containers vs VMs, engine, client–daemon, OCI, runtimes |
| 2 | [Images & layers](02-images-and-layers.md) | Read-only layers, tags, digests, image IDs |
| 3 | [Containers & lifecycle](03-containers-and-lifecycle.md) | create, run, stop, rm, states, PID 1 |
| 4 | [Dockerfile fundamentals](04-dockerfile-fundamentals.md) | FROM, RUN, COPY, ADD, WORKDIR, USER, EXPOSE |
| 5 | [Dockerfile advanced](05-dockerfile-advanced.md) | ARG vs ENV, ENTRYPOINT vs CMD, shell vs exec form |
| 6 | [Build, cache & multi-stage](06-build-cache-and-multi-stage.md) | docker build, cache rules, `--target`, slim images |
| 7 | [Networking](07-networking.md) | bridge, host, none, ports, DNS, user-defined networks |
| 8 | [Volumes & bind mounts](08-volumes-and-bind-mounts.md) | named volumes, bind mounts, tmpfs, permissions |
| 9 | [Docker Compose](09-docker-compose.md) | `compose.yaml`, services, networks, profiles, overrides |
| 10 | [Registry & distribution](10-registry-and-distribution.md) | push/pull, tags, image signing basics |
| 11 | [CLI, inspect & debugging](11-cli-inspect-and-debugging.md) | logs, exec, stats, events, inspect |
| 12 | [Resource limits](12-resource-limits.md) | CPU, memory, OOM, `ulimits` |
| 13 | [Security & secrets](13-security-and-secrets.md) | namespaces, capabilities, rootless, secrets patterns |
| 14 | [Health checks & signals](14-health-checks-and-signals.md) | HEALTHCHECK, SIGTERM grace periods |
| 15 | [Orchestration overview](15-orchestration-overview.md) | Swarm vs Kubernetes (conceptual) |
| 16 | [Best practices & patterns](16-best-practices-and-patterns.md) | `.dockerignore`, non-root, minimal bases |
| 17 | [Conceptual questions — full review](17-conceptual-questions.md) | Exam-style Q&A across all topics |
| 18 | [Buildx, context & troubleshooting](18-buildx-context-and-troubleshooting.md) | Remote builders, multi-arch, common failures |

---

## Code snippets in this guide

Examples are shown as **CLI commands**, **`Dockerfile` fragments**, and **`compose.yaml` snippets** inside the Markdown files. They are for learning; adapt names and versions to your environment.

---

## Quick navigation

**Begin here:** [→ 1. Introduction & architecture](01-introduction-and-architecture.md)

**Review:** [→ 17. Conceptual questions](17-conceptual-questions.md) · [→ 18. Buildx & troubleshooting](18-buildx-context-and-troubleshooting.md)
