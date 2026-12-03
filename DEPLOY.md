# Deploying on h64

App name on h64: `dfstash`.

## Hostnames (Traefik, via Cloudflare tunnel)

- `dfstash.bzr.lt` -> `web`
- `dfstashapi.bzr.lt` -> `api`

## Secrets (OpenBao)

- `POSTGRES_PASSWORD`
- `CLERK_PUBLISHABLE_KEY`
- `CLERK_SECRET_KEY`

Set with: `printf '%s' "$VALUE" | scripts/bao.sh secret set dfstash NAME` (run on h64, from `~/srv`).

## Deploy

```
ssh h64 'cd ~/srv && scripts/up.sh dfstash'
```

## Notes

- `POSTGRES_USER` (`app`), `POSTGRES_DB` (`profittracker`), `CORS_ORIGIN` and `VITE_API_URL`
  are hardcoded in `docker-compose.yml` (not secrets, no need to set them via OpenBao).
- `WEB_PORT`/`API_PORT` no longer exist — there are no host ports; Traefik reaches `web` and
  `api` over the `proxy` Docker network.
- The `ocr` service's healthcheck was broken on web6 (`$$PORT` in the Dockerfile `HEALTHCHECK`
  line was passed through literally to the container's shell, where `$$` means the shell's own
  PID, not the `PORT` env var — so the health-check URL was garbage). Fixed to `$PORT` in
  `apps/ocr-core/Dockerfile`.
