# Inception: Containerized Web Platform from Bare ISO to Monitored Service

## What this project is

Inception is a self-hosted web platform that is built entirely from source, with no
pre-built application images. It runs on a virtual machine that is also built
automatically. One command takes you from an official Debian ISO to a running,
TLS-secured, monitored, multi-service stack:

```
Debian ISO ──Packer──► VM image ──Vagrant──► running VM ──make──► 9 containers
```

The stack runs a production-shaped three-tier web application (NGINX → PHP-FPM →
MariaDB), adds the services a real hosting environment needs (object cache, file
transfer, database admin UI, static site), and adds black-box monitoring with
alerting on top.

The name comes from the nesting: services inside containers, inside a virtual
machine, inside a host.

## Why it matters professionally

Most developers use Docker by pulling an official image and writing a short compose
file. This project leaves out the pre-built images, so every layer has to be
understood and written by hand:

| Skill area | What you actually do in this project | Where it shows up in industry |
|---|---|---|
| **Infrastructure as Code** | Build a VM image from an ISO with Packer and an unattended installer, then manage its lifecycle with Vagrant | Golden-image pipelines, immutable infrastructure, CI runners |
| **Container engineering** | Write every Dockerfile from a minimal base, handle PID 1, signals and foreground processes | Every containerized backend, Kubernetes workloads |
| **Service orchestration** | Declare networks, volumes, secrets, health checks, startup ordering and restart policies | Docker Compose in dev, Kubernetes/ECS/Nomad in production |
| **Web infrastructure** | Reverse proxy, TLS termination, FastCGI, HTTP routing to several backends | Ingress controllers, API gateways, load balancers |
| **Security engineering** | Secret management, a private certificate authority, a minimal attack surface, a single entry point | DevSecOps, compliance (SOC 2, ISO 27001), zero-trust networking |
| **Data persistence** | Stateful services in ephemeral containers, idempotent initialization, durable storage | Database operations, StatefulSets, backup/restore |
| **Observability** | Synthetic probing, metrics collection, PromQL, alert rules | SRE, on-call, SLOs |
| **Automation** | POSIX shell, GNU Make, configuration templating, input validation | Build systems, CI/CD pipelines, platform tooling |

## Architecture at a glance

```
Host machine
└── VirtualBox VM (Debian; built by Packer, run by Vagrant)
    └── Docker bridge network "inception" (embedded DNS, resolves service names)

        client ──HTTPS :443──► nginx           (the only HTTP entry point)
                                 ├─ FastCGI :9000 ──► wordpress ──SQL :3306──► mariadb
                                 │                        └──── TCP :6379 ───► redis
                                 ├─ FastCGI :9000 ──► adminer   ──SQL :3306──► mariadb
                                 ├─ HTTP    :8080 ──► website
                                 └─ HTTP    :9090 ──► prometheus ──► blackbox ──probes──► all services

        client ──FTP :21 + :21000-21010──► ftp (shares the wordpress volume)

    Persistent data on the VM: ${DATA_PATH}/{mariadb,wordpress,certs,prometheus}
```

## Technology stack

| Layer | Technology |
|---|---|
| Image build | Packer (HCL2), Debian preseed |
| VM lifecycle | Vagrant, VirtualBox |
| Container runtime | Docker Engine, Docker Compose v2 |
| Base image | Alpine Linux 3.23 (pinned) |
| Edge / TLS | NGINX, OpenSSL (private root CA + leaf certificate) |
| Application | WordPress, PHP 8.4 FPM, WP-CLI |
| Database | MariaDB |
| Cache | Redis (LRU object cache) |
| File transfer | vsftpd (passive mode, chrooted) |
| DB administration | Adminer |
| Static site | darkhttpd |
| Monitoring | Prometheus, Blackbox Exporter, alert rules |
| Automation | GNU Make, POSIX sh, envsubst |

## Documentation map

| # | Document | Topic |
|---|---|---|
| 01 | [Architecture and design](01-architecture.md) | Request flow, repository layout, design principles |
| 02 | [Infrastructure as Code: the VM](02-infrastructure-as-code.md) | Hypervisors, Packer, preseed, Vagrant, Docker installation |
| 03 | [Container fundamentals](03-container-fundamentals.md) | Namespaces, cgroups, images, layers, Dockerfiles, PID 1 |
| 04 | [Orchestration with Compose](04-orchestration-compose.md) | Services, health checks, dependencies, restart policies |
| 05 | [Configuration, secrets, networking, storage](05-config-secrets-network-storage.md) | VM vs container, secrets vs env, bridge vs host, volumes vs bind mounts |
| 06 | [Edge layer: NGINX and TLS](06-edge-nginx-tls.md) | Reverse proxy, FastCGI routing, TLS, building a private CA |
| 07 | [Application tier: WordPress and PHP-FPM](07-application-tier.md) | PHP-FPM, FastCGI, WP-CLI, idempotent installation |
| 08 | [Data tier: MariaDB](08-data-tier.md) | Bootstrap initialization, authentication, least privilege |
| 09 | [Automation: shell and Make](09-automation.md) | Entrypoint pattern, idempotency, validation, secret generation |
| 10 | [Supporting services](10-supporting-services.md) | Redis, FTP, Adminer, static website |
| 11 | [Observability](11-observability.md) | Prometheus, Blackbox Exporter, PromQL, alerting |
| 12 | [Operations runbook](12-operations-runbook.md) | Verification, day-2 commands, troubleshooting |
| 13 | [Best practices and lessons learned](13-best-practices.md) | Security checklist, trade-offs, roadmap |

Each technology page follows the same outline: **what it is**, **why it is used here**,
**how it works**, **how this project implements it**, and **references** to official
documentation.
