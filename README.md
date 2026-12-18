# Gans gerecht!

Der Gans Simulator für unser jährliches Gansessen.

Serves `index.html` via nginx in Docker Compose. The page and nginx config are baked into the image (no bind mounts).

## Local

```bash
docker compose up -d --build
```

Open http://localhost:8080 (override the port with `PORT=3000 docker compose up -d`). The host port comes from `compose.override.yaml`, which Compose loads automatically.

Stop with `docker compose down`.

## Coolify

Coolify deploys `compose.yaml` only, which exposes port 80 to its proxy without binding a host port. Set the domain on the `web` service in Coolify.

---

Gans Galore! 🪿
