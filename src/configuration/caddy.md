# Caddy Configuration

## Global Block

```caddy
{
    email cert-renewal@mail.mmastro.dev
    admin off
    acme_dns cloudflare {$CLOUDFLARE_API_TOKEN}

    servers {
        trusted_proxies cloudflare
        protocols h1 h2 h3
    }
}
```

| Setting | Purpose |
|---|---|
| `admin off` | Disables the Caddy admin API. Manage via file + `systemctl reload caddy` only |
| `acme_dns cloudflare` | DNS-01 ACME challenge. Works for both orange and grey cloud. Requires `CLOUDFLARE_API_TOKEN` env var (`Zone → Zone → Read` + `Zone → DNS → Edit`, scope: All zones) |
| `trusted_proxies cloudflare` | Restores real client IP from `CF-Connecting-IP` on orange-cloud requests |
| `protocols h1 h2 h3` | Enables HTTP/3 (QUIC) in addition to HTTP/1.1 and HTTP/2 |

The `CLOUDFLARE_API_TOKEN` is injected via the systemd service override at
`/etc/systemd/system/caddy.service.d/override.conf`.

## Snippets

### `security_headers`

Applied to services that can use a strict `Content-Security-Policy: default-src 'self'`.

```caddy
(security_headers) {
    header {
        X-Content-Type-Options          "nosniff"
        X-Frame-Options                 "SAMEORIGIN"
        Strict-Transport-Security       "max-age=31536000; includeSubDomains; preload"
        Content-Security-Policy         "default-src 'self'; frame-ancestors 'self'"
        Referrer-Policy                 "strict-origin-when-cross-origin"
        Permissions-Policy              "geolocation=(), camera=(), microphone=()"
        -Server
        -X-Powered-By
    }
}
```

### `security_headers_no_CSP`

Applied to services that set their own CSP, use inline scripts/styles, or load external
resources. Using `default-src 'self'` on these would break the UI.

```caddy
(security_headers_no_CSP) {
    header {
        X-Content-Type-Options          "nosniff"
        X-Frame-Options                 "SAMEORIGIN"
        Strict-Transport-Security       "max-age=31536000; includeSubDomains; preload"
        Referrer-Policy                 "strict-origin-when-cross-origin"
        Permissions-Policy              "geolocation=(), camera=(), microphone=()"
        -Server
        -X-Powered-By
    }
}
```

> **Note:** Disable Cloudflare "Managed Transforms" in the CF dashboard to prevent
> duplicate security headers: Rules → Transform Rules → Managed Transforms → off.

### `require_auth`

Standard tier: OIDC session check via oauth2-proxy.

```caddy
(require_auth) {
    forward_auth localhost:4180 {
        uri /oauth2/auth
        copy_headers X-Auth-Request-User X-Auth-Request-Email X-Auth-Request-Groups
        header_up X-Real-IP {remote_host}

        @unauthorized status 401
        handle_response @unauthorized {
            redir * https://auth.mmastro.dev/oauth2/sign_in?rd=https://{http.request.host}{http.request.uri} 302
        }
    }
}
```

### `require_auth_admin`

Admin tier: LAN/VPN IP check first, then OIDC session check.

```caddy
(require_auth_admin) {
    @untrusted {
        not remote_ip 192.168.178.0/24
        not remote_ip 10.0.0.0/8      # ← update to actual WireGuard subnet
    }
    handle @untrusted {
        respond 403  # (with HTML body — see Caddyfile)
    }
    forward_auth localhost:4180 {
        uri /oauth2/auth
        copy_headers X-Auth-Request-User X-Auth-Request-Email X-Auth-Request-Groups
        header_up X-Real-IP {remote_host}

        @unauthorized status 401
        handle_response @unauthorized {
            redir * https://auth.mmastro.dev/oauth2/sign_in?rd=https://{http.request.host}{http.request.uri} 302
        }
    }
}
```

### `require_local`

Local tier: LAN/VPN IP check only — no OIDC session required. Use for internal tools that manage their own accounts (e.g. SonarQube).

```caddy
(require_local) {
    @untrusted {
        not remote_ip 192.168.178.0/24
        not remote_ip 10.0.0.0/8      # ← update to actual WireGuard subnet
    }
    handle @untrusted {
        respond 403
    }
}
```

> **Grey cloud required.** Orange cloud hides the real client IP behind Cloudflare's ranges, causing LAN IP checks to always fail with 403. Set the DNS record to grey cloud for any `require_local` service.

## Adding a New Site Block

```caddy
subdomain.mmastro.dev {
    import security_headers_no_CSP
    import require_auth          # or require_auth_admin / require_local for other tiers

    reverse_proxy localhost:PORT {
        header_up X-Forwarded-User {http.request.header.X-Auth-Request-User}
    }
}
```

Steps:
1. Add the DNS A record in Cloudflare
2. Add the site block to `/etc/caddy/Caddyfile`
3. Validate: `caddy validate --config /etc/caddy/Caddyfile`
4. Reload: `systemctl reload caddy`

## Validate and Reload

```bash
# Validate without reloading
caddy validate --config /etc/caddy/Caddyfile

# Validate and reload (only reloads if valid)
caddy validate --config /etc/caddy/Caddyfile && systemctl reload caddy
```

## Systemd Override

`/etc/systemd/system/caddy.service.d/override.conf`

```ini
[Service]
EnvironmentFile=/etc/caddy/caddy.env
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/var/lib/caddy /var/log/caddy /etc/caddy
```

`/etc/caddy/caddy.env` — one variable per line, no `export`, no quotes:

```
CLOUDFLARE_API_TOKEN=[PLACEHOLDER — NOT SET]
```

After editing either file: `systemctl daemon-reload && systemctl restart caddy`

> **Note:** `caddy validate` runs in the current shell and does not read the `EnvironmentFile`. It will always fail with "missing API token" unless you prefix the command: `CLOUDFLARE_API_TOKEN=test caddy validate --config /etc/caddy/Caddyfile`

## Cloudflare API Token

Required permissions for DNS-01 certificate issuance:

| Permission | Level |
|---|---|
| Zone → Zone → **Read** | All zones |
| Zone → DNS → **Edit** | All zones |

The resource scope must be **All zones** — a specific-zone scope causes the `caddy-dns/cloudflare` plugin's zone listing call to return empty results, failing with `expected 1 zone, got 0 for dev.`

Token character length can exceed 40 characters. If Caddy rejects it as invalid, the binary was built with an old version of `caddy-dns/cloudflare`. Rebuild:

```bash
curl -fsSL "https://caddyserver.com/api/download?os=linux&arch=amd64&p=github.com%2Fcaddy-dns%2Fcloudflare&p=github.com%2FWeidiDeng%2Fcaddy-cloudflare-ip" -o caddy \
  && chmod +x caddy \
  && mv caddy /usr/bin/caddy \
  && systemctl restart caddy
```

## Troubleshooting Certificate Renewal

### Check renewal status

```bash
journalctl -u caddy --since "1 hour ago" --no-pager --output=short-full 2>&1 | grep '"error"' | head -10
```

### Common failure modes

**`expected 1 zone, got 0 for dev.`**
Certmagic walks up the DNS hierarchy using SOA queries to find the zone boundary. If the server's resolver (`/etc/resolv.conf`) points to Fritz!Box (`192.168.178.1`), Fritz!Box drops the SOA response for `mmastro.dev` and certmagic reaches `dev.` finding nothing.

Fix: ensure `/etc/resolv.conf` contains `nameserver 1.1.1.1`, not the Fritz!Box IP. This is required on the Caddy host itself regardless of what LAN clients use.

```bash
cat /etc/resolv.conf          # must show nameserver 1.1.1.1
dig SOA mmastro.dev           # must return a SOA record
```

**`HTTP 403: Authentication error (Code 10000)`**
The token can read zones but cannot write DNS records. The token is missing `Zone → DNS → Edit` permission, or was scoped to a specific zone instead of All zones.

**`API token '' appears invalid`**
The `CLOUDFLARE_API_TOKEN` variable is empty. Either the `EnvironmentFile` path is wrong, `systemctl daemon-reload` was not run after adding it, or the Caddyfile still uses `{env.CLOUDFLARE_API_TOKEN}` (JSON syntax) instead of `{$CLOUDFLARE_API_TOKEN}` (Caddyfile syntax).

### Force re-issuance of all certificates

Only needed after clearing corrupted or staging-CA certificates:

```bash
rm -rf /var/lib/caddy/.local/share/caddy/certificates/
systemctl restart caddy
```

Caddy will obtain all certificates fresh. With DNS-01, expect 10–20 minutes for all domains to complete.
