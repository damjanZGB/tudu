# tududi — VPS deployment notes

Public URL: https://todo.octado.cloud
VPS: root@46.225.103.177
Deploy dir: `/root/tududi/`
Compose file: `docker-compose.prod.yml`
Image: `chrisvel/tududi:1.1.0-dev.17` (upstream prebuilt, pinned to a specific dev release)

> **Why pinned to `1.1.0-dev.X` instead of `:latest`?** Upstream's `:latest` tag was last republished 2026-03-27. Active development continues on the `1.1.0-dev.X` track. We hit an upstream bug (frontend ships a "test notification" button that calls `/api/test-notifications/trigger` — a route that didn't exist in `:latest`) that was fixed in commit `ea6d2b3` (PR #1047), included in builds from `1.1.0-dev.15` (2026-04-20) onward. Stay on a pinned `dev.X` tag and bump deliberately when a newer one is available.
Reverse proxy: caddy-docker-proxy (label-driven), shared `supabase_network_octado`
Monitoring: Beszel + beszel-agent + Portainer (auto-discover via Docker socket — no per-service config)

## Files in this directory

- `docker-compose.prod.yml` — committed.
- `.env.example` — committed; placeholders only.
- `.env` — **never committed.** Lives only on the VPS at `/root/tududi/.env`.
- `DEPLOYMENT.md` — this file.

## First-time deploy (already done at initial setup)

```bash
ssh root@46.225.103.177 "mkdir -p /root/tududi"
scp deploy/docker-compose.prod.yml root@46.225.103.177:/root/tududi/
# Then create /root/tududi/.env on the VPS via SSH heredoc — never SCP secrets.
ssh root@46.225.103.177 "cd /root/tududi && docker-compose -f docker-compose.prod.yml up -d"
```

## Routine update (newer image)

1. Check Docker Hub for newer dev tags: `curl -s "https://hub.docker.com/v2/repositories/chrisvel/tududi/tags/?page_size=10&ordering=last_updated"`
2. **Always back up first** (see "Backup the SQLite DB + uploads" below).
3. Edit the `image:` line in `docker-compose.prod.yml` (locally + on the VPS) to the new tag.
4. Pull and recreate:
   ```bash
   ssh root@46.225.103.177 "cd /root/tududi && \
     docker-compose -f docker-compose.prod.yml pull && \
     docker-compose -f docker-compose.prod.yml up -d"
   ```
5. Tail startup logs for migration errors before declaring done:
   ```bash
   ssh root@46.225.103.177 "docker logs tududi --tail 100"
   ```

The container restarts; SQLite db and uploads volumes survive.

### Known upstream issues (carry-forward as of 1.1.0-dev.17)

- Migration `20260420000004-make-password-optional` fails on installations that don't already have AI-feature columns (`ai_provider`, etc.) — it tries to `INSERT...SELECT` columns that don't exist, the transaction rolls back, and the migration row is not recorded in `SequelizeMeta`. This means it retries on every restart, producing log noise but no schema impact (the original users table shape is preserved). Track upstream for a fix.

### Reverse-proxy / trust-proxy note

This deployment runs behind `caddy-docker-proxy`. Tududi's express stack must be told to trust the proxy's `X-Forwarded-For` header so rate-limiting and session handling identify clients correctly. Add to `/root/tududi/.env` on the VPS:
```
TUDUDI_TRUST_PROXY=true
```
Without this, `express-rate-limit` will refuse to use the forwarded IP and emit `ERR_ERL_UNEXPECTED_X_FORWARDED_FOR` warnings; rate limits will apply per-proxy (i.e. globally) instead of per-client.

## Backup the SQLite DB + uploads

Run periodically (or before any update):

```bash
ssh root@46.225.103.177 'TS=$(date +%Y%m%d-%H%M%S); \
  mkdir -p /root/backups/tududi; \
  docker run --rm \
    -v tududi_db:/db:ro -v tududi_uploads:/uploads:ro \
    -v /root/backups/tududi:/out alpine \
    tar czf /out/tududi-data-$TS.tar.gz -C / db uploads; \
  ls -lh /root/backups/tududi/tududi-data-$TS.tar.gz'
```

## Restore (if a deploy goes bad)

```bash
ssh root@46.225.103.177 'cd /root/tududi && \
  docker-compose -f docker-compose.prod.yml stop tududi && \
  docker run --rm \
    -v tududi_db:/db -v tududi_uploads:/uploads \
    -v /root/backups/tududi:/in alpine \
    sh -c "rm -rf /db/* /uploads/* && tar xzf /in/tududi-data-<TS>.tar.gz -C /" && \
  docker-compose -f docker-compose.prod.yml up -d'
```

## Stop / start

```bash
# Stop (returns 502 via Caddy — preferable to broken content while debugging)
ssh root@46.225.103.177 "cd /root/tududi && docker-compose -f docker-compose.prod.yml stop"

# Start again
ssh root@46.225.103.177 "cd /root/tududi && docker-compose -f docker-compose.prod.yml up -d"
```

## Health & logs

```bash
ssh root@46.225.103.177 "docker ps --filter name=tududi --format 'table {{.Names}}\t{{.Status}}'"
ssh root@46.225.103.177 "docker logs tududi --tail 100 -f"
```

## Why no `--build`?

This deployment runs the upstream prebuilt image, not source from the cloned repo. The clone (`tuduli/`) is for reading and customizing source; the VPS runs `chrisvel/tududi:latest` directly. To customize, fork upstream, build a private image, and replace the `image:` field above.
