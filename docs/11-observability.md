# 11 · Observability: Prometheus and Blackbox Exporter

## Why monitoring is part of the platform

A platform that only reports "the containers are up" can still be broken: TLS could
be misconfigured, a port could be accidentally opened, or a certificate could be close
to expiry. This stack monitors itself **from the outside, the way a user would**, and
checks its own guarantees continuously, not just at deploy time.

## Components

**Blackbox Exporter** runs **synthetic probes** against endpoints over the network
("does this HTTPS URL answer? which TLS version was negotiated? when does the
certificate expire? is this TCP port open?") and exposes the results as metrics.

**Prometheus** is a time-series database and scraper. It **pulls** metrics endpoints
on a schedule, stores the samples, evaluates **alert rules**, and lets you query
everything with **PromQL**.

```
              ┌──────────── scrape every 15s ────────────┐
              ▼                                           │
Prometheus ──/probe?target=…&module=…──► Blackbox ──probes──► nginx:443 (HTTPS)
   │  stores samples (7-day retention)                    ├─► nginx:443, mariadb:3306,
   │  evaluates alerts.yml                                │   redis:6379, ftp:21 (TCP)
   ▼
NGINX https://${DOMAIN_NAME}/prometheus/   (TLS, the only way in)
```

## Probe modules (`blackbox.yml`)

| Module | Prober | Purpose |
|---|---|---|
| `https_2xx` | HTTP | The site answers over TLS (`fail_if_not_ssl`), with the TLS version and certificate expiry recorded |
| `tls_old` | HTTP, `max_version: TLS11` | **Negative test:** must *fail*. If it ever succeeds, legacy TLS was re-enabled. Currently run on demand (below), not scraped |
| `tcp_connect` | TCP | Each internal service port accepts connections |

Any module can be run by hand from inside the network:

```sh
docker exec prometheus wget -qO- \
  'http://blackbox:9115/probe?module=tls_old&target=https://nginx:443' | grep probe_success
# probe_success 0   ← expected: TLS 1.1 is refused
```

## Scrape configuration: the multi-target exporter pattern

The probe target is passed to the exporter as a URL parameter, so relabeling rewrites
each target into a request to Blackbox:

```yaml
- job_name: blackbox-tcp
  metrics_path: /probe
  params: { module: [tcp_connect] }
  static_configs:
    - targets: [nginx:443, mariadb:3306, redis:6379, ftp:21]
  relabel_configs:
    - source_labels: [__address__]   # nginx:443
      target_label: __param_target   # → ?target=nginx:443
    - source_labels: [__param_target]
      target_label: instance         # keep a readable label
    - target_label: __address__
      replacement: blackbox:9115     # actually scrape the exporter
```

Relabeling is one of the most important (and most confusing) Prometheus features. The
same mechanism drives Kubernetes service discovery.

## Alert rules (`alerts.yml`)

| Alert | Expression | `for` | Severity |
|---|---|---|---|
| `ServiceDown` | `probe_success == 0` | 1m | critical |
| `CertExpiringSoon` | `(probe_ssl_earliest_cert_expiry - time()) / 86400 < 14` | 1h | warning |

The `for:` clause prevents flapping: a condition has to hold for the whole duration
before the alert fires.

## Useful PromQL

```promql
probe_success                                          # 1 = up, 0 = down, per target
probe_tls_version_info                                 # negotiated TLS version
(probe_ssl_earliest_cert_expiry - time()) / 86400      # days until certificate expiry
probe_duration_seconds                                 # probe latency
```

**Failure drill:** `docker stop redis` → within about 15 s
`probe_success{instance="redis:6379"}` drops to 0 → `ServiceDown` goes from *pending*
to *firing* after 1 minute → `docker start redis` resolves it.

## Security-driven tool selection

Many popular container-monitoring tools require mounting the Docker socket or the
host's root filesystem. Either of those is **equivalent to root on the host**. A
read-only mount doesn't help, because the Docker API can still be called through the
socket.

| Tool | Host access needed | Risk |
|---|---|---|
| **Blackbox Exporter** (chosen) | None | Low. Never publish 9115, since it will probe any URL it's asked to |
| **Prometheus** (chosen) | None | Low. Unauthenticated by default, so keep it behind the proxy |
| Grafana, Uptime Kuma | None (unless given the socket) | Low–medium |
| node-exporter | `/proc`, `/sys`, often `/` | Medium |
| cAdvisor, Promtail with Docker discovery | Docker socket and/or `/var/lib/docker` | High |
| Portainer | Docker socket, by design | Critical |

**The trade-off:** black-box probing gives no per-container CPU or memory history
(`docker stats` covers that ad hoc). Visibility was traded for a monitoring stack that
needs **no mounts, no capabilities and no root**: Blackbox and Prometheus both run as
the unprivileged `prometheus` user. Explaining a trade-off like this clearly is a core
SRE and security-engineering skill.

## References
- Prometheus overview: <https://prometheus.io/docs/introduction/overview/>
- Configuration and relabeling: <https://prometheus.io/docs/prometheus/latest/configuration/configuration/>
- Alerting rules: <https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/>
- PromQL basics: <https://prometheus.io/docs/prometheus/latest/querying/basics/>
- Multi-target exporter pattern: <https://prometheus.io/docs/guides/multi-target-exporter/>
- Blackbox Exporter: <https://github.com/prometheus/blackbox_exporter>
- Prometheus security model: <https://prometheus.io/docs/operating/security/>
