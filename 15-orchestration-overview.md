# Orchestration overview

**Navigation:** [Index](README.md) · [← Previous](14-health-checks-and-signals.md) · [Next: Best practices & patterns →](16-best-practices-and-patterns.md)

---

## From one host to many

**Docker Compose** fits **dev** and **small single-host** deployments. **Production clusters** usually use:

- **Docker Swarm** — built-in clustering (simpler; declining vs Kubernetes in many orgs).
- **Kubernetes (K8s)** — industry default for large-scale orchestration.

Both schedule containers (**pods** in K8s are the unit; Swarm uses **services**), handle **replicas**, **rolling updates**, **secrets**, and **networking** across nodes.

## Swarm (mental sketch)

```bash
docker swarm init
docker service create --name web -p 80:80 --replicas 3 nginx:alpine
```

Overlay networks connect tasks across nodes.

## Kubernetes (mental sketch)

You rarely `docker run` in prod — you apply YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: myregistry/api:1.4.0@sha256:...
          ports:
            - containerPort: 3000
```

K8s pulls OCI images like Docker but manages **scheduling, probes, autoscaling, service mesh**, etc.

## Sidecar pattern

Two containers in one **pod** (K8s) share network namespace — common for proxies, log shippers.

## Conceptual checkpoint

- **Why Kubernetes over Compose at scale**: self-healing across machines, rich ecosystem, declarative desired state for large teams.
- **Image parity**: same artifact (`myapp@digest`) can run on Docker, Swarm, K8s — **runtime config** differs (env, mounts, orchestration).

---

**Next:** [Best practices & patterns →](16-best-practices-and-patterns.md)
