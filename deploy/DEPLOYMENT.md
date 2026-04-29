# tududi — VPS deployment notes

Public URL: https://todo.octado.cloud
VPS: root@46.225.103.177
Deploy dir: `/root/tududi/`
Compose file: `docker-compose.prod.yml`
Image: `tududi-local:1.1.0-dev.17-csrf-fix` (custom-built from this fork; see "Build procedure" below)

> **Why a custom image?** Upstream's `:latest` was last republished 2026-03-27, and even the latest `1.1.0-dev.X` builds ship a frontend bug — `NotificationsTab.tsx` issues `/api/test-notifications/trigger` POSTs without the project's standard `x-csrf-token` header (every other authenticated POST uses `getCsrfToken()` from `frontend/utils/csrfService.ts`). lusca rejects the request → 500. The branch `fix/notifications-csrf-token` in this repo applies the 2-line fix; the image is built from there on the VPS. **Drop the custom image and switch back to `chrisvel/tududi:<tag>` once upstream merges the PR.**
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

## Build procedure (custom image)

Source-of-truth branch on the fork: `fix/notifications-csrf-token` at `damjanZGB/tudu`. Build happens on the VPS (no host toolchain required — everything runs inside the alpine builder stage):

```bash
ssh root@46.225.103.177 "set -e; \
  mkdir -p /root/tududi-build && cd /root/tududi-build && \
  rm -rf src && \
  git clone --depth 1 -b fix/notifications-csrf-token https://github.com/damjanZGB/tudu.git src && \
  cd src && docker build -t tududi-local:1.1.0-dev.17-csrf-fix ."
```

> **Why git-clone-on-VPS, not tar-from-Windows?** The dev machine is Windows, and `core.autocrlf` rewrites shell-script line endings to CRLF on checkout. A tarred Windows working copy carries `#!/bin/bash\r\n` shebangs — Linux then tries to invoke an interpreter literally named `/bin/bash\r` and the container crashloops with `exec ... no such file or directory`. Cloning fresh on Linux gives LF endings naturally.

After build, recreate the container to pick up the new image:

```bash
ssh root@46.225.103.177 "cd /root/tududi && \
  docker-compose -f docker-compose.prod.yml up -d"
```

## Routine update (when upstream publishes a fixed image)

When `chrisvel/tududi` publishes a release that includes the CSRF fix from PR #upstream-pr-number-here:

1. **Back up first** (see below).
2. Edit `docker-compose.prod.yml` `image:` field back to `chrisvel/tududi:<tag>`.
3. Pull and recreate:
   ```bash
   ssh root@46.225.103.177 "cd /root/tududi && \
     docker-compose -f docker-compose.prod.yml pull && \
     docker-compose -f docker-compose.prod.yml up -d"
   ```
4. Optional cleanup: `docker rmi tududi-local:1.1.0-dev.17-csrf-fix` and `rm -rf /root/tududi-build/`.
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
