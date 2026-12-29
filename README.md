# nginx-security-configs

> Production Nginx security configurations — hardened headers, rate limiting, SSL/TLS setup. Battle-tested on SaaS platforms running Node.js + Next.js.

## Contents

| File | Purpose |
|------|---------|
| `nginx-hardened.conf` | Main nginx.conf with security headers, rate limit zones, SSL/TLS hardening |
| `sites-available/app.conf` | HTTPS vhost for Node.js / Next.js — rate limiting per route type |

## Security headers implemented

| Header | Value | Protects against |
|--------|-------|-----------------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | Protocol downgrade, MITM |
| `X-Frame-Options` | `DENY` | Clickjacking |
| `X-Content-Type-Options` | `nosniff` | MIME sniffing attacks |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Referrer leakage |
| `Permissions-Policy` | Disables geolocation, microphone, camera, USB, payment | Unnecessary API access |
| `Content-Security-Policy` | Same-origin default | XSS, injection |

**Version disclosure removed:** `server_tokens off` strips Nginx version from all responses. Combined with `more_clear_headers` (optional module), eliminates `Server`, `X-Powered-By`, and framework version headers.

## Rate limiting zones

```
api:    1 req/s   (burst 20)   — general API endpoints
auth:   10 req/m  (burst 5)    — login, register, forgot-password
static: 200 req/m (burst 50)   — JS, CSS, images
```

The `auth` zone implements aggressive throttling on authentication endpoints — primary defense against brute-force attacks. Pairs well with [fail2ban-filters](https://github.com/chaicoo/fail2ban-filters) for IP banning on 429 responses.

## SSL/TLS configuration

- TLS 1.2 and 1.3 only (TLS 1.0 and 1.1 disabled)
- Strong cipher suite (ECDHE + AES-GCM + ChaCha20)
- OCSP stapling enabled
- Session ticket rotation off (perfect forward secrecy)

## Usage

```bash
# Replace the global nginx.conf
sudo cp nginx-hardened.conf /etc/nginx/nginx.conf

# Install the vhost (replace yourdomain.com)
sudo cp sites-available/app.conf /etc/nginx/sites-available/app
sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app

# Test and reload
sudo nginx -t && sudo systemctl reload nginx
```

## Real-world context

Applied to two production domains serving a SaaS platform with real user traffic. Post-hardening:
- Zero version/stack disclosure in HTTP headers
- HSTS enforced across all subdomains
- Rate limiting prevented automated credential stuffing (paired with Fail2ban)

## Related repos

- [devsecops-toolkit](https://github.com/chaicoo/devsecops-toolkit) — monitoring and backup scripts
- [fail2ban-filters](https://github.com/chaicoo/fail2ban-filters) — custom Fail2ban filters for HTTP attacks
- [security-report-templates](https://github.com/chaicoo/security-report-templates) — vulnerability report templates
