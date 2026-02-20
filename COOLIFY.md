# OpenClaw on Coolify (Cloudflare Tunnel)

This repo includes `docker-compose.yaml` for Coolify.

## 1. Create the Coolify app

- In Coolify, create a new app from your GitHub repo.
- Select **Docker Compose** and point it to `docker-compose.yaml`.
- Set service port to `18789` for `openclaw-gateway`.

## 2. Set environment variables in Coolify

- `OPENCLAW_GATEWAY_TOKEN` (required): generate a long random value.
- Optional model/session vars if you use them:
  - `CLAUDE_AI_SESSION_KEY`
  - `CLAUDE_WEB_SESSION_KEY`
  - `CLAUDE_WEB_COOKIE`

## 3. Configure Coolify domain

- Add `ai.sherpackage.com` as the domain for the `openclaw-gateway` service.
- Enable HTTPS in Coolify for that domain.

## 4. Cloudflare Tunnel routing

Point your Cloudflare Tunnel ingress for `ai.sherpackage.com` to your Coolify public endpoint.

Typical pattern:

- `ai.sherpackage.com` -> `https://<your-coolify-public-url>`

If your tunnel targets the Coolify host directly, route to the Coolify reverse proxy entrypoint (usually `http://<coolify-host>:80` or `https://<coolify-host>:443`).

## 5. First login

- Open `https://ai.sherpackage.com`.
- Paste `OPENCLAW_GATEWAY_TOKEN` when prompted in the UI.
