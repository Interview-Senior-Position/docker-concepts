# Conceptual questions — full review

**Navigation:** [Index](README.md) · [← Previous](16-best-practices-and-patterns.md) · [Next: Buildx & troubleshooting →](18-buildx-context-and-troubleshooting.md)

---

Exam-style questions across the series. Try answering **without scrolling** to the answer block.

---

## Architecture & fundamentals

**Q1.** In one sentence, what is the difference between a Docker **image** and a **container**?

<details>
<summary>Answer</summary>

An **image** is an immutable template (layers + metadata); a **container** is a running (or created/stopped) **instance** of an image with a writable thin layer on top.
</details>

**Q2.** Why can a Linux container not run a Windows executable on a Linux Docker host (without emulation)?

<details>
<summary>Answer</summary>

Containers **share the host kernel**: Linux containers need Linux binaries/syscalls; Windows executables require the Windows kernel APIs.
</details>

**Q3.** What do **namespaces** and **cgroups** contribute to containers on Linux?

<details>
<summary>Answer</summary>

**Namespaces** isolate what processes *see* (PIDs, mounts, network, etc.). **cgroups** limit and account *resources* (CPU, memory, pids).
</details>

---

## Images & builds

**Q4.** Why does Dockerfile instruction order affect **build cache** hits?

<details>
<summary>Answer</summary>

When an instruction’s **inputs change** (e.g., `COPY` files, `RUN` script), that layer and **all subsequent layers** are rebuilt. Stable lines should come **early**.
</details>

**Q5.** What is the benefit of **multi-stage** builds?

<details>
<summary>Answer</summary>

Compile or bundle in a **fat builder** stage, then copy **only artifacts** into a **minimal runtime** image — smaller surface, faster deploys, no compilers in prod.
</details>

**Q6.** Why prefer **`COPY`** over **`ADD`** for normal project files?

<details>
<summary>Answer</summary>

`ADD` has extra magic (URLs, tar auto-extract) that can surprise you; `COPY` is predictable for simple file copies.
</details>

---

## Dockerfile semantics

**Q7.** What is the difference between **`ARG`** and **`ENV`**?

<details>
<summary>Answer</summary>

`ARG` is primarily **build-time** configuration and does not persist in the runtime environment by default; **`ENV`** sets variables that remain in the **running container** unless overridden.
</details>

**Q8.** Compare **shell form** and **exec form** for `CMD`.

<details>
<summary>Answer</summary>

**Exec form** (`["nginx","-g","daemon off;"]`) runs the binary directly (PID 1 friendly, proper signals). **Shell form** runs via `/bin/sh -c`, which can **complicate signal handling** and process supervision.
</details>

**Q9.** Does `EXPOSE 8080` publish port 8080 to the host?

<details>
<summary>Answer</summary>

**No.** It documents intent. Publishing requires **`docker run -p`** or Compose **`ports:`**.
</details>

---

## Containers & process model

**Q10.** What signal does **`docker stop`** send first, and what happens after the grace period?

<details>
<summary>Answer</summary>

**SIGTERM** to PID 1, then **SIGKILL** if the process does not exit within the timeout (`-t`, default 10s).
</details>

**Q11.** Why is running the wrong thing as **PID 1** problematic?

<details>
<summary>Answer</summary>

PID 1 owns special **signal default behaviors** and **child reaping** responsibilities; shells or wrappers can mishandle **SIGTERM** or accumulate **zombies**.
</details>

---

## Networking

**Q12.** On the default **bridge** network, can container `A` resolve hostname `B` by container name?

<details>
<summary>Answer</summary>

Generally **no** — automatic **embedded DNS** for container names works on **user-defined** bridge networks, not the legacy default `bridge`.
</details>

**Q13.** What does `-p 8080:80` map?

<details>
<summary>Answer</summary>

Host port **8080** → container port **80** (TCP by default) via NAT on bridge networking.
</details>

**Q14.** What is a key tradeoff of **`--network host`** on Linux?

<details>
<summary>Answer</summary>

Uses the **host network stack directly** (no published port mapping); can simplify performance-sensitive networking but **weakens isolation** and **hurts portability** across environments.
</details>

---

## Storage

**Q15.** Where is data written inside a container’s writable layer stored, and what happens on `docker rm`?

<details>
<summary>Answer</summary>

On the host’s storage backing the graph driver; **removing the container deletes** that writable layer unless data lives in a **volume** or **bind mount** retained on the host.
</details>

**Q16.** When is a **bind mount** preferable to a **named volume**?

<details>
<summary>Answer</summary>

When you need **explicit host paths** (e.g., editing source on the host during dev) or tight integration with host tooling; named volumes are better for **opaque persistent state** like DB files managed by Docker.
</details>

---

## Compose & operations

**Q17.** Does Compose **`depends_on`** wait until Postgres accepts SQL connections?

<details>
<summary>Answer</summary>

**Not by default** — it orders startup but does **not** guarantee **readiness**. Use **healthchecks** + `depends_on` conditions (where supported) or retry logic in the app.
</details>

**Q18.** Difference between **`docker attach`** and **`docker exec`**?

<details>
<summary>Answer</summary>

`attach` connects to the **main process** stdio; `exec` starts an **additional process** inside the container’s namespaces (common for shells).
</details>

---

## Registry & distribution

**Q19.** Why pin images by **digest** in production?

<details>
<summary>Answer</summary>

Tags can **move**; digest identifies an **immutable manifest**, improving **reproducibility** and **supply-chain** traceability.
</details>

---

## Security

**Q20.** Why is mounting **`/var/run/docker.sock`** into a container dangerous?

<details>
<summary>Answer</summary>

It exposes the **Docker API**; a compromised container can often **create privileged containers** or escape to **full host control**.
</details>

**Q21.** Name two techniques to reduce filesystem tampering in production containers.

<details>
<summary>Answer</summary>

Examples: **`--read-only`** root with **tmpfs** for temp paths; run as **non-root**; **minimal** base images; **image scanning**; avoid baking **secrets** into layers.
</details>

---

## Health & orchestration

**Q22.** What is a common pitfall of aggressive **`HEALTHCHECK`** settings during app warm-up?

<details>
<summary>Answer</summary>

The container may flap **`unhealthy`** before listeners are ready — tune **`start_period`**, timeouts, and probe endpoints (**`/health`** vs deep dependency checks).
</details>

**Q23.** In one line, why do many teams choose **Kubernetes** over Compose for large production?

<details>
<summary>Answer</summary>

Kubernetes provides **cluster-wide scheduling, self-healing, scaling, rolling updates, and rich ecosystem** beyond single-host `compose up`.
</details>

---

## Snippet challenge

**Q24.** You need `npm ci` to re-run only when `package-lock.json` changes. Show the Dockerfile lines achieving that (before copying the rest of the app).

<details>
<summary>Answer</summary>

```dockerfile
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```
</details>

**Q25.** Write a Compose service `web` using image `nginx:1.27-alpine` published on host port **8080** pointing to container **80**.

<details>
<summary>Answer</summary>

```yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
```
</details>

---

**Next:** [Buildx, context & troubleshooting →](18-buildx-context-and-troubleshooting.md)

**Back to index:** [README.md](README.md)
