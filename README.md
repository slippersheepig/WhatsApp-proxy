# WhatsApp Proxy

Multi-architecture Docker build based on [WhatsApp/proxy](https://github.com/WhatsApp/proxy) (`haproxy:lts-alpine`), automatically updated when the upstream HAProxy LTS image changes.

## Images

- Docker Hub: `sheepgreen/waproxy:latest`
- GHCR: `ghcr.io/sheepgreen/waproxy:latest`

Supported platforms: `linux/386`, `linux/amd64`, `linux/arm64`, `linux/arm/v6`, `linux/arm/v7`, `linux/ppc64le`, `linux/riscv64`, `linux/s390x`.

## Quick Start (`docker-compose.yml`)

```yaml
services:
  proxy:
    image: sheepgreen/waproxy:latest
    container_name: waproxy
    restart: always
    ports:
      - "80:80"     # HTTP
      - "443:443"   # HTTPS
      - "587:587"   # whatsapp.net
      - "5222:5222" # JABBER (XMPP)
      - "7777:7777" # whatsapp.net
      - "8080:8080" # HTTP with accept-proxy processing
      - "8199:8199" # HAProxy statistics & Prometheus metrics (/metrics)
      - "8222:8222" # JABBER (XMPP) with accept-proxy processing
      - "8443:8443" # HTTPS with accept-proxy processing
    healthcheck:
      test: ["CMD", "/usr/local/bin/healthcheck.sh"]
      interval: 10s
      start_period: 5s
```

> **Tip:** If you do not need external access to the HAProxy statistics page, bind port `8199` to localhost only (`"127.0.0.1:8199:8199"`).
