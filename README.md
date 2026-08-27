# Node-RED Security Hardening

Practical Node-RED security variants using Nginx, Fail2ban and localhost binding.

This document summarizes four security architectures discussed and tested for a Node-RED installation exposed through a router.

## Common assumptions

- Node-RED runs on port `1880`
- Node-RED `adminAuth` is enabled
- Nginx is used as a reverse proxy
- Nginx access logging is enabled
- Failed Node-RED editor logins appear as:

```text
POST /auth/token ... 403
```

- Fail2ban monitors the Nginx access log

Example Fail2ban filter:

```ini
[Definition]
failregex = ^<HOST> .* "POST /auth/token HTTP/.*" 403 .*
ignoreregex =
```

---

## Variant 1 — HTTP + Nginx + Full IP Ban

### Architecture

```text
Internet / LAN
      |
      v
   Nginx :80
      |
      v
Node-RED :1880
```

Example jail:

```ini
[nodered]
enabled = true
filter = nodered
backend = polling

action = route

logpath = /var/log/nginx/access.log

maxretry = 5
findtime = 600
bantime = 300
```

Meaning:

- 5 failed login attempts
- within 10 minutes
- full source IP ban
- ban duration: 5 minutes

The important line is:

```ini
action = route
```

This blocks the entire source IP address, including Nginx, Node-RED, SSH and other services on the same host.

**Status: tested successfully.**

---

## Variant 2 — HTTP + Nginx + Ban Only Port 80

Instead of blocking the entire source IP, Fail2ban blocks only TCP port `80`.

Example action:

```ini
action = nftables[type=multiport, port="80", protocol="tcp"]
```

Result:

- HTTP through Nginx port `80` is blocked
- SSH port `22` remains accessible
- Direct Node-RED port `1880` remains accessible if Node-RED still listens on all interfaces

**Status: tested successfully.**

---

## Variant 3 — HTTPS + Nginx + Ban Only Port 443

### Architecture

```text
Internet
   |
   v
Nginx HTTPS :443
   |
   v
Node-RED :1880
```

A self-signed certificate can be used.

Example Fail2ban action:

```ini
action = nftables[type=multiport, port="443", protocol="tcp"]
```

Example jail:

```ini
[nodered]
enabled = true
filter = nodered
backend = polling

port = 443
protocol = tcp

action = nftables[type=multiport, port="443", protocol="tcp"]

logpath = /var/log/nginx/access.log

maxretry = 5
findtime = 600
bantime = 600
```

Result:

- HTTPS access is blocked for the attacker
- SSH remains accessible
- Direct Node-RED port `1880` remains accessible if not separately restricted

**Status: tested successfully.**

---

## Variant 4 — HTTPS + Nginx + Fail2ban + Node-RED on Localhost

This is the hardened version of Variant 3.

### Architecture

```text
Internet
   |
   v
Nginx HTTPS :443
   |
   v
127.0.0.1:1880
   |
   v
Node-RED
```

In `settings.js`:

```javascript
uiHost: "127.0.0.1",
```

Example file:

```text
/mnt/dietpi_userdata/node-red/settings.js
```

Restart:

```bash
sudo systemctl restart node-red
```

Verify:

```bash
sudo ss -ltnp | grep -E '1880|443'
```

Expected:

```text
127.0.0.1:1880
0.0.0.0:443
[::]:443
```

Effect:

- Node-RED port `1880` is no longer reachable directly from LAN or WAN
- Nginx remains able to proxy to `http://127.0.0.1:1880`
- All external access must pass through Nginx

---

## Summary

| Variant | Public entry | Ban scope | Direct 1880 |
|---|---|---|---|
| 1 | HTTP `:80` | Full IP | Possible |
| 2 | HTTP `:80` | Port 80 only | Possible |
| 3 | HTTPS `:443` | Port 443 only | Possible |
| 4 | HTTPS `:443` | Public Nginx entry | Closed to LAN/WAN |

Recommended progression:

1. Start with Variant 1 because it is simple and easy to verify
2. Bind Node-RED to `127.0.0.1`
3. Add HTTPS if encrypted remote access is required
4. Use port-specific nftables bans if preserving SSH access during a web ban is important

---

## Additional observation: `/ui`

The Node-RED editor login can be detected reliably in Nginx logs by:

```text
POST /auth/token ... 403
```

Other Node-RED interfaces such as `/ui` may use a different authentication mechanism.

For example:

```text
GET /ui ... 401
```

A separate Fail2ban rule may therefore be required if the dashboard/user interface also needs protection against repeated authentication attempts.
