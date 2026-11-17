# Deployment

MatStat is a **single-tenant, single-process** web app: one instance for one
coaching staff, protected by a password, reached through a browser. This page
covers the supported install paths. Day-two tasks live in [[Operations]]; fixes
live in [[Troubleshooting]].

## Requirements

- **Nix** with flakes enabled. The flake supplies Python 3.13, ffmpeg,
  mkvtoolnix, and every runtime dependency.
- A Linux or macOS host. The NixOS module is Linux-only; the package itself also
  builds on macOS.
- Disk space for video. Uploads and reels live under the data root, which keeps a
  configurable free-space reserve.
- For a public deployment: a DNS name and a TLS-terminating reverse proxy (Caddy
  or Nginx). A [Dockerfile](#run-as-a-docker-container) is included for non-Nix
  hosts that deploy with containers; NixOS users should use the module.

> **Never run multiple uvicorn workers.** Jobs, cancellation, sessions, and
> in-flight transcodes are held in process memory.

## Topology

```mermaid
flowchart TB
    U[Browser] -->|HTTPS 443| P[Caddy / Nginx]
    P -->|HTTP loopback| A[MatStat uvicorn<br/>one process]
    A --> D[(Data root)]
    D --> C[cfg/]
    D --> V[vids/]
    D --> S[stats/]
    D --> T[tmp/]
    A -->|ffmpeg / ffprobe| F[ffmpeg]
```

Keep the app bound to `127.0.0.1` behind a proxy. The proxy must preserve the
public `Host` header, set `X-Forwarded-Proto`, allow WebSocket upgrades on `/ws`,
and raise its body limit to match `MATSTAT_MAX_REQUEST_MB`.

## Deploy on NixOS (recommended)

The flake exports `nixosModules.default`. It runs MatStat as a hardened systemd
service, creates the data tree, seeds the default configuration on first start,
and can provision Caddy with automatic HTTPS.

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";
    matstat.url = "github:MDKattner/MatStat";
  };

  outputs = { self, nixpkgs, matstat, ... }: {
    nixosConfigurations.host = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        matstat.nixosModules.default
        {
          services.matstat = {
            enable = true;
            passwordFile = "/etc/matstat/matstat.env";
            virtualHost = "matstat.example.com"; # optional; enables Caddy + HTTPS
          };
          services.caddy.openFirewall = true;
        }
      ];
    };
  };
}
```

### Create the secret file

`passwordFile` is a systemd `EnvironmentFile` read at service start. It must be a
runtime path, not a Nix path, so the password never enters the store. Put at
least the login password in it; `MATSTAT_SECRET` is optional but recommended so
rotating the password does not invalidate existing sessions.

```bash
sudo install -d -m 0750 /etc/matstat
sudo install -m 0600 /dev/null /etc/matstat/matstat.env
sudoedit /etc/matstat/matstat.env
```

```bash
MATSTAT_PASSWORD=StrongPassword
MATSTAT_SECRET=change-me-to-a-long-random-string
```

A secrets manager such as sops-nix or agenix can materialize the same file at
boot; point `passwordFile` at its runtime path.

### DNS and firewall

- Point the `virtualHost` name (A/AAAA) at the host.
- Open ports 80 and 443 for Caddy with `services.caddy.openFirewall = true`, or
  add `networking.firewall.allowedTCPPorts = [ 80 443 ];`.
- Leave `host` at its default `127.0.0.1`. Caddy connects over loopback; do not
  expose the app port directly.

### Deploy and verify

```bash
sudo nixos-rebuild switch --flake .#host

systemctl status matstat
curl -fsS http://127.0.0.1:8000/readyz
curl -fsS https://matstat.example.com/readyz
journalctl -u matstat -f
```

The data root defaults to `/var/lib/matstat` and holds `cfg/`, `vids/`, `stats/`,
`tmp/`, and `MatStat.log`. Compiled sequences live in
`stats/wrestler_data/matstat.db`; startup creates it if missing. The module
**never overwrites existing configuration** on upgrade.

### Module options

| Option | Default | Purpose |
| --- | --- | --- |
| `enable` | `false` | Enable the service. |
| `package` | flake package | Override the MatStat package. |
| `user` / `group` | `matstat` | Service account that owns the data root. |
| `stateDir` | `/var/lib/matstat` | Writable data root. Must be outside `/home` and `/root`; the service uses `ProtectHome = true`, so evaluation fails with an explanation otherwise. |
| `host` / `port` | `127.0.0.1` / `8000` | App bind address. Keep loopback behind a proxy. |
| `virtualHost` | `null` | Caddy hostname; enables Caddy and defaults `secureCookie` to `true`. |
| `openFirewall` | `false` | Opens the app port directly. Prefer the proxy. |
| `forwardedAllowIps` | `127.0.0.1,::1` | Proxy addresses trusted for `X-Forwarded-*`. |
| `maxUploadMb` | `4096` | Per-file upload cap. |
| `maxRequestMb` | `8192` | Total request cap; also enforced by Caddy when `virtualHost` is set. |
| `maxUploadFiles` | `20` | Files per upload request. |
| `minFreeMb` | `1024` | Free-space reserve uploads may not consume. |
| `auth` | `true` | Password authentication; requires `passwordFile`. |
| `passwordFile` | `null` | Runtime EnvironmentFile with `MATSTAT_PASSWORD` (and optional `MATSTAT_SECRET`). |
| `sessionHours` | `12` | Login lifetime. Only one session is active at a time. |
| `secureCookie` | follows `virtualHost` | `Secure` cookie attribute. |
| `visibleLogging` | `false` | Show the in-browser log panel. |
| `extraEnvironment` | `{}` | Extra `MATSTAT_*` variables. |

## Deploy on a non-NixOS host

Build the package and keep an out-link so the store path survives garbage
collection:

```bash
sudo nix --extra-experimental-features 'nix-command flakes' \
  build .#default -o /var/lib/matstat-pkg
```

Create the service account, data tree, and default configuration:

```bash
sudo useradd --system --home /var/lib/matstat --shell /usr/sbin/nologin matstat
sudo install -d -o matstat -g matstat -m 0750 \
  /var/lib/matstat/{cfg,vids/untaged,vids/taged,vids/clips,stats/wrestler_data,stats/reports,tmp}
sudo cp -n /var/lib/matstat-pkg/share/matstat/cfg/* /var/lib/matstat/cfg/
```

Create a root-owned environment file:

```bash
sudo install -d -m 0750 /etc/matstat
sudo install -m 0600 /dev/null /etc/matstat/matstat.env
sudoedit /etc/matstat/matstat.env
```

Install `/etc/systemd/system/matstat.service`:

```ini
[Unit]
Description=MatStat wrestling analysis web app
After=network.target

[Service]
Type=simple
User=matstat
Group=matstat
WorkingDirectory=/var/lib/matstat
EnvironmentFile=/etc/matstat/matstat.env
Environment=MATSTAT_ROOT=/var/lib/matstat
Environment=MATSTAT_HOST=127.0.0.1
Environment=MATSTAT_PORT=8000
Environment=MATSTAT_SECURE_COOKIE=1
Environment=MATSTAT_FORWARDED_ALLOW_IPS=127.0.0.1
ExecStart=/var/lib/matstat-pkg/bin/matstat
Restart=on-failure
RestartSec=3
TimeoutStopSec=30
UMask=0077
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/matstat

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now matstat
curl -fsS http://127.0.0.1:8000/readyz
```

Set `MATSTAT_SECURE_COOKIE=0` only for a deliberate plain-HTTP test; otherwise
the browser will not send the session cookie and login appears to loop. The
packaged launcher embeds its Python path and accepts `MATSTAT_HOST`,
`MATSTAT_PORT`, `MATSTAT_ROOT`, and `MATSTAT_FORWARDED_ALLOW_IPS`.

### Run from source

```bash
nix develop
MATSTAT_AUTH=off uvicorn scripts.web.app:app --reload --timeout-graceful-shutdown 10  # trusted LAN only
MATSTAT_PASSWORD='strong password' uvicorn scripts.web.app:app --timeout-graceful-shutdown 10  # login enabled
```

`nix run .#` uses the current directory as the data root. Isolate a test run with
`MATSTAT_ROOT=$(mktemp -d)`.

## Run as a Docker container

This path is **only for hosts without Nix or NixOS**. It is a deployment
convenience, not a second packaging output: on NixOS use the module above, and
on any host with Nix prefer `nix build .#default` (see
[Run from source](#run-from-source) and the systemd example).

The repository ships a minimal, two-stage `Dockerfile`. It builds
`packages.default` from the pinned `flake.lock` inside the official `nixos/nix`
image, so the host only needs Docker or Podman — no Nix installation. The
builder keeps Nix and every build input; the final image is the same minimal
`nixos/nix` base plus only MatStat's runtime closure (Python, ffmpeg,
mkvtoolnix, the app). The container runs MatStat as a single process, and all
mutable state lives in `/data`.

Build from the repository root:

```bash
docker build -t matstat:0.2.2 .
# Podman: podman build -t matstat:0.2.2 .
```

Only the tracked application sources are copied in. `.dockerignore` excludes
`vids/`, `stats/`, `tmp/`, the wiki, `tests/`, and a real `cfg/Wrestlers.json`,
so personal data and media can never end up in an image. On first start the
entrypoint creates the data tree and copies the packaged default config only
where a file does not already exist, exactly like the NixOS module's
`ExecStartPre`.

Run it with a named volume and the usual environment variables:

```bash
docker volume create matstat-data
docker run -d --name matstat \
  -p 127.0.0.1:8000:8000 \
  -v matstat-data:/data \
  --restart unless-stopped \
  -e MATSTAT_PASSWORD='a long passphrase' \
  -e MATSTAT_SECRET="$(openssl rand -hex 32)" \
  matstat:0.2.2
curl -fsS http://127.0.0.1:8000/readyz
```

- Authentication is on by default. Without `MATSTAT_PASSWORD` the container
  exits with the usual startup error; `-e MATSTAT_AUTH=off` is for a trusted
  LAN only. A stable `MATSTAT_SECRET` keeps sessions valid across restarts.
- Everything writable lives under `/data`: `cfg/`, `vids/`, `stats/`, `tmp/`,
  and `MatStat.log`. Back up that volume; the layout and backup steps are in
  [[Operations]].
- Do not run more than one container against the same volume. Jobs, sessions,
  and transcodes are in memory and assume a single process.
- The image sets `MATSTAT_HOST=0.0.0.0` and `MATSTAT_PORT=8000`. Publish to
  loopback only (`-p 127.0.0.1:8000:8000`) when a proxy runs on the host.
- Behind a TLS proxy, set `MATSTAT_SECURE_COOKIE=1` and
  `MATSTAT_FORWARDED_ALLOW_IPS` to the proxy's address as seen from the
  container (the Docker bridge gateway, often `172.17.0.1`, when the proxy is
  another container's host). See [Put MatStat behind HTTPS](#put-matstat-behind-https).
- To upgrade, rebuild the image from the new revision and recreate the
  container with the same volume. Existing config is never overwritten.

`MATSTAT_PACKAGE_DIR` overrides the packaged launcher location (`/app/result`)
if you mount a `nix build` output yourself; it is not needed for normal use.

## Put MatStat behind HTTPS

The proxy must preserve the public `Host` header and send `X-Forwarded-Proto`.
MatStat checks `Origin` against `Host` for cross-origin write protection and uses
the forwarded scheme for secure cookies and HSTS. Keep WebSocket upgrades enabled
for `/ws`.

**Caddy** (what the NixOS module configures):

```caddyfile
matstat.example.com {
    request_body {
        max_size 8GB
    }
    reverse_proxy 127.0.0.1:8000
}
```

**Nginx** (the `map` belongs in the `http {}` block):

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl http2;
    server_name matstat.example.com;
    client_max_body_size 8192m;

    ssl_certificate     /etc/ssl/certs/matstat.crt;
    ssl_certificate_key /etc/ssl/private/matstat.key;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_buffering off;
        proxy_read_timeout 3600s;
    }
}
```

Set `MATSTAT_FORWARDED_ALLOW_IPS` to the proxy address (loopback for a local
proxy). Never use a wildcard unless the proxy is fully trusted. Align the proxy
body limit with `MATSTAT_MAX_REQUEST_MB`.

Direct uvicorn TLS is possible on a single host:

```bash
MATSTAT_HOST=0.0.0.0 MATSTAT_SECURE_COOKIE=1 \
MATSTAT_PASSWORD=... ./result/bin/matstat \
  --ssl-keyfile /etc/ssl/private/matstat.key \
  --ssl-certfile /etc/ssl/certs/matstat.crt
```

## Environment variable reference

These apply to the package, `nix run`, and the module's `extraEnvironment`.

| Variable | Default | Purpose |
| --- | --- | --- |
| `MATSTAT_ROOT` | current directory | Data root; the app `chdir`s here. |
| `MATSTAT_HOST` | `127.0.0.1` | Bind address. |
| `MATSTAT_PORT` | `8000` | Bind port. |
| `MATSTAT_AUTH` | `on` | `off` disables login. Never public. |
| `MATSTAT_PASSWORD` | — | Login password; required when auth is on. |
| `MATSTAT_SECRET` | password-derived | Cookie-signing key; set to keep sessions across password rotation. |
| `MATSTAT_SESSION_HOURS` | `12` | Login lifetime. |
| `MATSTAT_SECURE_COOKIE` | `0` | `1` sets the `Secure` cookie attribute; required over HTTPS. |
| `MATSTAT_FORWARDED_ALLOW_IPS` | `127.0.0.1,::1` | Trusted proxy addresses. |
| `MATSTAT_MAX_UPLOAD_MB` | `4096` | Per-file upload cap. |
| `MATSTAT_MAX_REQUEST_MB` | `8192` | Total request cap. |
| `MATSTAT_MAX_UPLOAD_FILES` | `20` | Files per request. |
| `MATSTAT_ALLOWED_EXTENSIONS` | `.mkv,.mp4,.mov,.webm,.m4v` | Accepted upload extensions. |
| `MATSTAT_MIN_FREE_MB` | `1024` | Free-space reserve. |
| `MATSTAT_HSTS_MAX_AGE` | `31536000` | HSTS max-age over HTTPS; `0` disables. |
| `MATSTAT_VISIBLE_LOGGING` | `0` | Show the in-browser log panel. |
| `MATSTAT_SHUTDOWN_GRACE` | `10` | Seconds shutdown waits for running jobs to cancel before abandoning them. Positive numbers only; invalid values fall back to 10. |
| `MATSTAT_LOG_LEVEL` | `INFO` | File-log verbosity (`DEBUG`, `INFO`, `WARNING`, ...). Invalid values fall back to `INFO`. |
| `MATSTAT_LOG_FILE` | `MatStat.log` | Log path, resolved against `MATSTAT_ROOT`. Rotates at 5 MiB with 3 backups. |

## Build and verify the package

```bash
nix build .#default
nix flake check
```

The flake copies only **git-tracked** `scripts/` and `cfg/` files into the store.
That is deliberate: untracked real rosters (`cfg/Wrestlers.json`) and media must
never enter a deployment. Stage changes before building, or the build still sees
the previous tracked revision.

## Next steps

- [[Operations]] — probes, logs, upgrades, backups, disk management.
- [[Troubleshooting]] — symptom-driven fixes.
- [[API Reference]] — probes and HTTP surface.
