# Production HTTPS

The public IP uses trusted TLS on ports 8082, 8084, 8085, 8086 and 8087.
The central gateway at `/opt/coco-admin-https` proxies to this compose file's
loopback-only HTTP listeners 18082 and 18084–18087. Preserve these mappings.

Production `.env` must retain:

- `PUBLIC_API_BASE_URL=https://187.127.149.191:8082/api/v1`
- HTTPS CORS origins for the five public frontend ports (preserve other authorized origins).
- `FORWARDED_ALLOW_IPS` restricted to this installation's private Docker network.

The nginx configuration preserves the public Host port and forwarded HTTPS scheme.
The central gateway supplies API/media/WebSocket routing for all portals.
Certificate renewal is handled by `coco-admin-https-renew.timer` for every port.
