# 04 · Orchestration with Docker Compose

## What it is

Docker Compose defines and runs multi-container applications from one declarative
YAML file. Since v2 it is a Docker CLI plugin (`docker compose`).

## Why use it

Without Compose, running this stack would mean creating the network and four volumes
by hand, building nine images, and running nine containers, each with a dozen flags,
in the right order. Compose replaces all of that with **one file that describes the
desired state**, and the tool works out how to reach it.

That shift from *imperative* ("run these commands") to *declarative* ("this is what
should exist") is the same idea behind Kubernetes manifests, Terraform and
Ansible. Learning it with Compose carries over directly to those tools.

### The same image with and without Compose

The image is identical either way. What changes is **how it is configured and
orchestrated**:

- **Without Compose:** `docker build`, then `docker run -p … -v … --network … -e …
  --restart …` for every container. You handle ordering, naming and cleanup yourself.
- **With Compose:** ports, volumes, networks, environment, secrets, restart policy,
  health checks and dependencies are declared together. `up` builds and starts
  everything in dependency order, and `down` removes it cleanly.

**References**
- Overview: <https://docs.docker.com/compose/>
- Application model: <https://docs.docker.com/compose/intro/compose-application-model/>
- Compose file reference: <https://docs.docker.com/reference/compose-file/>

---

## Structure of the project's compose file

```yaml
name: inception           # project name: prefixes the resources it creates
services:   { … }         # one entry per container
networks:   { … }         # user-defined bridge network
volumes:    { … }         # named volumes (persistent state)
secrets:    { … }         # files mounted at /run/secrets/<name>
```

## Service keys and why each one is used

| Key | Purpose | How it is used here |
|---|---|---|
| `build: ./requirements/nginx` | Build from a local Dockerfile | Every service is built. Nothing is pulled except the Alpine base |
| `image: nginx:inception` | Name + tag for the built image | Explicit, non-`latest` tag that matches the service name |
| `pull_policy: build` | Never try to pull this image | Prevents Compose from fetching the public `nginx` image if the local one is missing |
| `container_name` | Stable container name | Readable `docker ps` and simple `docker exec` |
| `restart: unless-stopped` | Restart on crash and after reboot | Self-healing, but respects a deliberate manual stop |
| `ports` | Publish to the host | Only nginx (443) and ftp (21 + passive range) |
| `networks` | Attach to the network | All services share the `inception` bridge |
| `volumes` | Mount persistent storage | Named volumes only. nginx mounts WordPress **read-only** (`:ro`) |
| `env_file` | Inject non-secret configuration | `.env` |
| `secrets` | Mount credentials as files | Each service gets **only** the secrets it needs |
| `healthcheck` | Define what "working" means | Every service has one (see below) |
| `depends_on.condition: service_healthy` | Wait for readiness, not just start | Builds the startup DAG |
| `init: true` | tini as PID 1 | Used by ftp (forks per connection) |

---

## Health checks: defining "ready"

`depends_on` on its own only orders **container start**. MariaDB can take several
seconds to initialize after its container starts, and WordPress would fail if it
connected too early. A health check defines what readiness means, service by service:

| Service | Health check | What it proves |
|---|---|---|
| mariadb | `mariadb-admin ping` | The server accepts connections |
| wordpress | `wp core is-installed` | WordPress is installed **and** the database is reachable |
| nginx | `nginx -t` + HTTPS request to `/healthz` | The configuration is valid and TLS is being served |
| redis | `redis-cli -a <pw> ping` → `PONG` | Authentication works and the server responds |
| adminer | `cgi-fcgi -bind -connect 127.0.0.1:9000` | PHP-FPM answers FastCGI |
| website, prometheus, blackbox | HTTP GET on a health endpoint | The HTTP server is up |
| ftp | `nc -z 127.0.0.1 21` | The control port is listening |

Then:

```yaml
wordpress:
  depends_on:
    mariadb:
      condition: service_healthy
```

This removes the need for "wait until the database is up" polling loops in scripts.
**Kubernetes readiness and liveness probes** work the same way, so the habit of
defining health precisely carries over directly.

> In Compose YAML a literal `$` is written `$$`. A single `$` is interpolated by
> Compose before the container ever sees it.

**References**
- `healthcheck`: <https://docs.docker.com/reference/compose-file/services/#healthcheck>
- Startup order: <https://docs.docker.com/compose/how-tos/startup-order/>

---

## Restart policies

| Policy | Restarts when… |
|---|---|
| `no` | never |
| `on-failure[:N]` | the exit code is non-zero |
| `always` | always, including after a manual stop once the daemon restarts |
| `unless-stopped` | like `always`, except after an explicit manual stop |

`unless-stopped` gives self-healing after crashes and VM reboots, and it respects an
operator who deliberately stopped a service.

**Testing the policy correctly:** kill the process from outside Docker, the way a real
crash would:

```sh
sudo kill -9 "$(docker inspect -f '{{.State.Pid}}' nginx)"
```

`docker kill` / `docker stop` are recorded as *intentional* stops, so the restart
policy won't fire.

**Reference:** <https://docs.docker.com/engine/containers/start-containers-automatically/>

---

## Variable interpolation vs `env_file`

These are two different mechanisms that are easy to confuse:

| | Interpolation `${VAR}` | `env_file:` / `environment:` |
|---|---|---|
| Who reads it | Compose, while parsing the YAML | The container process, at runtime |
| Where the values come from | Shell env > `--env-file` / `.env` | The listed file |
| Example | `device: ${DATA_PATH}/mariadb` | `DOMAIN_NAME` inside nginx's entrypoint |

Useful syntax: `${VAR:-default}`, and `${VAR:?error message}` to fail fast when a
required variable is missing.

**Reference:** <https://docs.docker.com/reference/compose-file/interpolation/>

---

## Essential commands

```sh
C="docker compose -f srcs/docker-compose.yml --env-file srcs/.env -p inception"
$C up -d --build          # build + start (what `make` runs)
$C ps                     # status + health
$C logs -f wordpress      # follow one service
$C exec mariadb sh        # shell inside a service
$C config                 # print the fully resolved YAML (best debugging tool)
$C down                   # remove containers + network
$C down -v --rmi all      # also remove volumes and images
```

`docker compose config` shows exactly what Compose understood after interpolation.
Check it first when something "should work".
