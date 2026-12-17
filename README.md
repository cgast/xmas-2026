# xmas-2026

Serves `index.html` via nginx in Docker Compose. The page and nginx config are baked into the image (no bind mounts), so it also deploys on hosts like Coolify.

```bash
docker compose up -d --build
```

Open http://localhost:8080 (override the port with `PORT=3000 docker compose up -d`).

Stop with `docker compose down`.
