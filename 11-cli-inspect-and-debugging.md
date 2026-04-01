# CLI, inspect & debugging

**Navigation:** [Index](README.md) · [← Previous](10-registry-and-distribution.md) · [Next: Resource limits →](12-resource-limits.md)

---

## Inspection and metadata

```bash
docker inspect web
docker inspect --format '{{ .NetworkSettings.IPAddress }}' web
docker image inspect myapp:1.0
```

## Logs

```bash
docker logs web
docker logs -f --tail 100 web
docker logs --since 10m web
```

## Exec into a running container

```bash
docker exec -it web sh
docker exec web curl -s localhost/health
```

If `sh`/`bash` missing (distroless), use **debug sidecar** or **copy binaries** as a last resort.

## Resource usage

```bash
docker stats
docker top web
```

## Events (audit stream)

```bash
docker events
```

## Copy files

```bash
docker cp web:/var/log/nginx/access.log ./access.log
docker cp ./local.conf web:/etc/nginx/conf.d/default.conf
```

## Clean up

```bash
docker system df
docker system prune -a --volumes   # destructive: removes unused images/networks/volumes
```

## Conceptual checkpoint

- **`attach` vs `exec`**: `attach` reconnects to **main process** stdio; `exec` starts a **new** process inside namespaces.

```bash
docker attach web   # Ctrl+C may stop PID 1 — be careful
```

---

**Next:** [Resource limits →](12-resource-limits.md)
