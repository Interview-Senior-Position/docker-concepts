# Introduction & architecture

**Navigation:** [Index](README.md) · [Next: Images & layers →](02-images-and-layers.md)

---

## What is Docker?

**Docker** is a platform for packaging, shipping, and running applications in **isolated user-space environments** called **containers**, built from **images**. The Docker **Engine** (daemon) enforces isolation using OS features (namespaces, cgroups on Linux; analogous mechanisms on Docker Desktop).

## Containers vs virtual machines

| Aspect | Container | Traditional VM |
|--------|-------------|------------------|
| **OS** | Shares the host kernel; userland in the container | Full guest OS with its own kernel |
| **Startup** | Typically seconds or less | Minutes, heavier |
| **Size** | Often tens–hundreds of MB per image | GBs per VM image |
| **Isolation** | Process/filesystem/network isolation; **same kernel** as host | Stronger boundary at the hypervisor |

Containers are **not** “mini-VMs” from a kernel perspective on Linux: they are **isolated processes** (trees) with their own filesystem view.

## High-level architecture

```
docker CLI  --(REST/socket)-->  dockerd (daemon)
                                     |
                     containerd / runc (OCI runtime)
                                     |
                              Linux kernel (namespaces, cgroups)
```

- **`docker` CLI**: what you type in the terminal.
- **`dockerd`**: persistent daemon; manages images, containers, networks, volumes.
- **containerd / runc**: lower-level runtime that actually starts containers per the **Open Container Initiative (OCI)** spec.

## Images and containers (mental model)

- **Image**: read-only **template** (stack of **layers**) + configuration defaults.
- **Container**: **runnable instance** of an image — a writable thin layer on top (*copy-on-write*).

Many containers can run from one image.

## Typical workflow (snippet)

```bash
# Pull a published image
docker pull nginx:1.27-alpine

# Run a container from it (detached, map port 8080 -> 80 in container)
docker run -d --name web -p 8080:80 nginx:1.27-alpine

# List running containers
docker ps

# Stop and remove
docker stop web
docker rm web
```

## Why teams use Docker

- **Reproducible builds** and environments (“works on my machine” ↓).
- **Portable** artifacts: same image in dev, CI, staging, production (with caveats around arch/OS).
- **Dependency bundling**: libraries and app bits travel with the image.
- **Density**: many small services on one host compared to one VM per app.

## Conceptual checkpoint

- **Same kernel**: why a Windows container image does not run natively on a Linux Docker host (and vice versa for different OS families/architecture without emulation).

---

**Next:** [Images & layers →](02-images-and-layers.md)
