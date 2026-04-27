# Fix: Server Action ID Mismatch During Zero-Downtime Deploy

## Context

When deploying with 0 downtime, users encounter "Failed to find Server Action 'x'" errors. This happens because:

1. Next.js embeds hashed Server Action IDs in both server chunks AND client JS bundles at build time
2. The current deployment syncs static files separately from the container restart
3. During the sync/restart window, old client JS (with old action IDs) can be served while the new server has different IDs
4. Docker Compose does a simple `up -d` which replaces containers without graceful rolling updates

## Solution

Configure Docker Compose with proper rolling updates using `update_config`, and restructure the deployment to be atomic.

### Files to Modify

| File | Change |
|------|--------|
| `deploy/docker-compose.prebuilt.yml` | Add `update_config` for rolling updates with `grace_period` |
| `deploy/sync-built.sh` | Stop services BEFORE syncing, restart AFTER syncing completes |

### Changes

#### 1. `deploy/docker-compose.prebuilt.yml` — Add rolling update config

```yaml
services:
  web:
    deploy:
      update_config:
        parallelism: 1
        delay: 10s
        failure_action: rollback
        monitor: 30s
        max_failure_ratio: 0
      rollback_config:
        parallelism: 1
        delay: 10s
        monitor: 30s
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

#### 2. `deploy/sync-built.sh` — Atomic deployment

The key fix: **Stop services → Sync all files → Build image → Start services**

Current flow (problematic):
```
sync static → sync app → build image → docker up -d
             ↑ problem: old container serves new static files momentarily
```

New flow:
```
docker compose stop web → sync everything → build image → docker compose up -d
                         ↑ atomic: container down during sync
```

Modified `sync-built.sh`:
```bash
# Before "Deploy on server" section, stop the web container
ssh ... << 'EOF'
docker compose stop web
EOF

# Then sync happens while container is stopped

# After sync completes, build and start
ssh ... << 'EOF'
docker compose up -d --build web
EOF
```

## Why This Works

1. **Old container is stopped before sync** — no requests handled during deployment
2. **All files synced atomically** — server chunks + static files always match
3. **Rolling update with health checks** — new container must pass health check before Caddy routes traffic
4. **Caddy's active health checks** — will not route to unhealthy container

## Verification

1. Run `bun run build` locally
2. Run `./deploy/sync-built.sh`
3. During deployment, check `docker logs deploy-web-1` — should show no errors
4. curl the health endpoint repeatedly during deploy — should always return 200 or fail fast, never stale action errors
