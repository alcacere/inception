# 01 · Architecture and Design

## Design goals

1. **Reproducible from nothing.** A fresh clone plus `make vm` and `make` gives an
   identical environment, with no manual steps and no "works on my machine".
2. **Built, not pulled.** Every service image is built from a pinned minimal base
   (`alpine:3.23`). No pre-built application images are used, so the full supply
   chain is visible and auditable.
3. **One process per container.** Each service runs as PID 1 in the foreground in its
   own container, so it can be scaled, restarted and debugged on its own.
4. **A single, encrypted entry point.** Only NGINX is reachable over HTTP(S), and only
   on port 443 with TLS 1.2/1.3. Every backend is private to the Docker network.
5. **Secrets never live in code or images.** Credentials are generated locally, kept
   out of version control and mounted at runtime as files.
6. **State survives anything but an explicit wipe.** Containers can be destroyed and
   rebuilt freely. Data lives on durable storage, and initialization is idempotent.
7. **Observable by default.** The platform continuously checks its own security and
   availability guarantees from the outside.

## Request flow

### A dynamic page (WordPress)

```
Browser
  │ 1. DNS: ${DOMAIN_NAME} → VM IP (/etc/hosts)
  │ 2. TCP :443 + TLS handshake (TLS 1.2/1.3, cert signed by the local root CA)
  ▼
nginx
  │ 3. try_files $uri → the file doesn't exist → rewrite to /index.php?$args
  │ 4. location ~ \.php$ → fastcgi_pass wordpress:9000
  ▼
wordpress (php-fpm)
  │ 5. A worker from the pool executes index.php
  │ 6. Object lookup → redis:6379 (hit: return / miss: continue)
  │ 7. SQL query → mariadb:3306
  ▼
mariadb → rows → PHP renders HTML → FastCGI response → nginx → TLS → browser
```

### A static asset (CSS, JS, uploaded image)

NGINX mounts the same `wordpress` volume (read-only) and serves the file directly.
PHP is never involved. This separation is why web servers and application runtimes
are split in production: static traffic is cheap, dynamic traffic is expensive.

### Startup order

Health-gated dependencies form a directed acyclic graph (DAG). A service starts only
when its dependencies report **healthy**, not merely "started":

```
mariadb ──healthy──► wordpress ──healthy──► nginx
   │                     └──────healthy──► ftp
   └──healthy──► adminer
blackbox ──healthy──► prometheus
redis, website (independent)
```

## Repository layout

```
.
├── Makefile                      # Single entry point for every operation
├── secrets/                      # Generated credentials (git-ignored)
├── srcs/
│   ├── docker-compose.yml        # Declarative description of the whole stack
│   ├── .env.example              # Committed template of non-secret configuration
│   ├── .env                      # Local configuration (git-ignored)
│   └── requirements/
│       ├── mariadb/              # One build context per service
│       │   ├── Dockerfile
│       │   ├── .dockerignore
│       │   ├── conf/             # Static configuration copied into the image
│       │   └── tools/            # Runtime scripts (entrypoint)
│       ├── wordpress/
│       ├── nginx/
│       ├── tools/                # Host-side helpers: secret generation, validation
│       └── bonus/                # Supporting services: redis, ftp, adminer,
│                                 # website, prometheus, blackbox
├── vm/
│   ├── packer/                   # VM image definition (HCL2 + preseed + provisioners)
│   ├── scripts/                  # build-box, up, destroy, cluster-setup
│   └── Vagrantfile               # VM runtime definition
└── docs/                         # This documentation
```

### Why this structure works

- **One build context per service.** `docker build` sends only that directory to the
  daemon, so an image can never accidentally include another service's files or a
  secret. Each `.dockerignore` tightens this further.
- **`conf/` vs `tools/`.** This separates *what the service is configured with* from
  *what runs to prepare it*. A reviewer knows where to look.
- **`secrets/` outside `srcs/`.** Secrets are physically separate from the build
  contexts, so no `COPY` instruction can reach them.
- **Template + local copy (`.env.example` → `.env`).** The template documents every
  variable and is versioned. The real file stays local. This is the same pattern as
  Twelve-Factor config and Kubernetes ConfigMaps.
- **The Makefile as the interface.** Operators don't need to remember long
  `docker compose` invocations. `make`, `make down`, `make logs` and `make fclean`
  are the contract.
- **VM code next to application code.** The infrastructure that runs the app is
  versioned with the app, which is the core idea of Infrastructure as Code.

## Network topology

| Port | Exposed to | Service | Protocol |
|---|---|---|---|
| 443 | Host | nginx | HTTPS (TLS 1.2/1.3) |
| 21, 21000–21010 | Host | ftp | FTP control + passive data |
| 9000 | Internal only | wordpress, adminer | FastCGI |
| 3306 | Internal only | mariadb | MySQL protocol |
| 6379 | Internal only | redis | RESP |
| 8080 | Internal only | website | HTTP |
| 9090 | Internal only | prometheus | HTTP |
| 9115 | Internal only | blackbox | HTTP |

Port 80 is intentionally **not** served: plaintext HTTP is refused at the TCP level.
FTP is the only extra published service, because FTP's two-channel protocol cannot
be carried through an HTTP reverse proxy.

## Persistent storage

| Volume | Mounted in | Holds | Lose it and… |
|---|---|---|---|
| `mariadb` | mariadb | Database files | All content, users and comments are gone |
| `wordpress` | wordpress, nginx (ro), ftp | Core, themes, plugins, uploads | Site files are gone |
| `certs` | nginx | Root CA + server certificate and key | Certificates are regenerated, and clients must re-trust the CA |
| `prometheus` | prometheus | Time-series data (7-day retention) | Monitoring history is gone |

Redis deliberately has **no volume**: it is a cache, and a cold cache is a
performance event, not data loss.
