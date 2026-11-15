# 03 · Container Fundamentals

## What a container really is

A container is **not a lightweight VM**. It is an ordinary Linux process that the
kernel isolates using several mechanisms:

| Mechanism | Controls | Example |
|---|---|---|
| **Namespaces** | What the process can *see* | Its own PID tree, network stack, mount table, hostname, IPC, user IDs |
| **cgroups** | What the process can *use* | CPU shares, memory limit, I/O, max PIDs |
| **Capabilities, seccomp, no-new-privileges** | What the process is *allowed to do* | A "root" process that still can't load kernel modules |
| **Union filesystem (overlayfs)** | What the process sees as `/` | Read-only image layers + one writable layer |

There is **no guest kernel**. Every container shares the host kernel, which is why
containers start in milliseconds and also why kernel vulnerabilities matter.

### The runtime stack

```
docker CLI ──REST over /var/run/docker.sock──► dockerd ──► containerd ──► runc ──► your process
```

- **dockerd** handles the API, image builds, networks and volumes.
- **containerd** manages the container lifecycle. Kubernetes talks to it directly.
- **runc** is the OCI runtime: it creates namespaces and cgroups, then `exec`s your
  process.

Because these pieces are standardized by the **OCI** (Open Container Initiative), an
image built here runs unchanged on Kubernetes, ECS, Podman or any other OCI runtime.

**References**
- Docker overview: <https://docs.docker.com/get-started/docker-overview/>
- `namespaces(7)`: <https://man7.org/linux/man-pages/man7/namespaces.7.html>
- `cgroups(7)`: <https://man7.org/linux/man-pages/man7/cgroups.7.html>
- `capabilities(7)`: <https://man7.org/linux/man-pages/man7/capabilities.7.html>
- OCI: <https://opencontainers.org/>

---

## Images, layers and the build cache

| Image | Container |
|---|---|
| A read-only template: stacked layers + metadata (CMD, ENV, USER, …) | A running or stopped instance of an image, plus a thin writable layer |
| Created by `docker build` | Created by `docker run` / `docker compose up` |
| Identified by `name:tag` and a content digest | Identified by name/ID, and has state |

Every `RUN`, `COPY` or `ADD` creates a **layer**. Layers are content-addressed and
cached, so if an instruction and its inputs haven't changed, the cached layer is
reused. **Order matters:** put what rarely changes (package installs) before what
changes often (configuration files) to keep rebuilds fast.

Anything written to a container's writable layer is **lost when the container is
removed**. That is why databases and uploaded files must live in volumes
(see [05](05-config-secrets-network-storage.md)).

---

## Writing Dockerfiles

| Instruction | Purpose | Practice applied in this project |
|---|---|---|
| `FROM alpine:3.23` | Base image | **Pinned version**, never `latest`: builds are reproducible and upgrades are deliberate |
| `RUN apk add --no-cache …` | Build-time command | `--no-cache` keeps the package index out of the layer, so images stay smaller |
| `COPY conf/x /etc/x` | Add files from the build context | `COPY` instead of `ADD`, which can fetch URLs and auto-extract archives |
| `ENV` / `ARG` | Build or runtime variables | **Never secrets**: both are visible in `docker history` and `docker inspect` |
| `EXPOSE 9000` | Documents the listening port | Doesn't publish anything. Publishing happens in Compose `ports:` |
| `USER www` | Drop root | Used where the service doesn't need root at startup (website, blackbox, prometheus) |
| `ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]` | Fixed executable | **Exec form** (JSON array), so signals reach the process |
| `CMD ["php-fpm84", "-F"]` | Default arguments to the entrypoint | Can be overridden for debugging: `docker run img sh` |

### Exec form vs shell form

```dockerfile
CMD ["nginx", "-g", "daemon off;"]   # exec form: nginx is PID 1 and receives SIGTERM
CMD nginx -g "daemon off;"           # shell form: /bin/sh is PID 1 and may swallow SIGTERM
```

With the shell form, `docker stop` often waits for its 10-second timeout and then
SIGKILLs the process, so there is no graceful shutdown and requests in flight are lost.

### `.dockerignore`

Excludes files from the build context sent to the daemon. This makes builds faster
and prevents leaking `.git`, editor files or local configuration into an image.

### Supply-chain integrity

Third-party artifacts downloaded during a build should be **pinned to a version and
verified by checksum**. The Adminer image does this:

```dockerfile
RUN curl -sSLo index.php https://github.com/vrana/adminer/releases/download/v4.8.1/adminer-4.8.1.php \
 && echo "2fd7e6d8…  index.php" | sha256sum -c -
```

If the upstream file is ever tampered with, the build fails instead of shipping it.

**References**
- Dockerfile reference: <https://docs.docker.com/reference/dockerfile/>
- Build best practices: <https://docs.docker.com/build/building/best-practices/>
- Build cache: <https://docs.docker.com/build/cache/>

---

## PID 1, daemons and foreground processes

**A container lives exactly as long as its PID 1 lives.**

Traditional servers **daemonize**: they fork into the background and the parent exits.
In a container this is fatal, because PID 1 exits, the container stops, and the
restart policy starts it again in an endless crash loop.

Keeping a container "alive" with a placeholder process (an endless sleep, or tailing
an empty file) while the real service runs in the background is an **anti-pattern**:

- the real service can crash while the container still reports "Up", so restart
  policies and health-based orchestration never react;
- `docker stop` signals the placeholder, not the service, so there is no graceful
  shutdown;
- the service's output never reaches `docker logs`.

**The correct approach** is to run each service in the foreground as PID 1:

| Service | Foreground configuration used |
|---|---|
| NGINX | `-g 'daemon off;'` |
| PHP-FPM | `php-fpm84 -F` |
| MariaDB | `mariadbd` (foreground by default) |
| Redis | `daemonize no` |
| vsftpd | `background=NO` |
| darkhttpd, Prometheus, Blackbox | foreground by default |

### What PID 1 is responsible for

1. **Signal handling.** The kernel doesn't apply default signal actions to PID 1, so it
   must handle SIGTERM explicitly. Real servers do this. Plain shell scripts usually
   don't.
2. **Reaping zombies.** Orphaned children are re-parented to PID 1, which must
   `wait()` for them. vsftpd forks a process per connection, so its service uses
   `init: true`. Compose then injects **tini** as PID 1 to forward signals and reap
   children.

### The entrypoint pattern

```dockerfile
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["mariadbd"]
```

```sh
#!/bin/sh
set -eu
# one-time / per-start setup: read secrets, initialize data, render config
exec "$@"      # replace the shell with CMD, so the service becomes PID 1
```

`exec` replaces the shell process instead of creating a child. This is the same
pattern used by the official images of Postgres, MySQL, Redis and others.

**References**
- Running multiple processes: <https://docs.docker.com/engine/containers/multi-service_container/>
- `--init` / tini: <https://github.com/krallin/tini>
- "Containers and signal handling: why you need to care about PID 1":
  <https://denibertovic.com/posts/containers-and-signal-handling-why-you-need-to-care-about-pid-1/>

---

## Alpine Linux as the base image

**What it is.** A minimal distribution (~8 MB) built on **musl libc** and **BusyBox**,
with the `apk` package manager.

**Why.** Small images pull and start faster, and fewer installed packages means fewer
CVEs to track. Alpine is a common base for production images for this reason.

**Things that differ from Debian/Ubuntu**
- `apk add --no-cache` instead of `apt-get install`.
- `/bin/sh` is BusyBox `ash`, not bash, so entrypoints are written in **POSIX sh**.
- BusyBox tool flags differ (`adduser -D -H -u 1000 …`).
- PHP packages are versioned by name (`php84`, `php84-fpm`, …).
- musl vs glibc can matter for some compiled binaries. That isn't a problem here,
  because everything comes from Alpine's repositories.

**Version policy.** The base is pinned (`alpine:3.23`) and bumped deliberately, with a
single search across all Dockerfiles.

**References**
- Releases: <https://alpinelinux.org/releases/>
- Package search: <https://pkgs.alpinelinux.org/packages>

---

## Everyday Docker CLI

```sh
docker build -t name:tag <ctx>      docker images
docker run --rm -it <img> sh        docker ps -a
docker logs -f <c>                  docker exec -it <c> sh
docker inspect <c|img|vol|net>      docker history <img>     # layers + instructions
docker top <c>                      docker stats             # processes / live resources
docker volume ls|inspect            docker network ls|inspect
docker system df                    docker system prune -a
```

**Reference:** <https://docs.docker.com/reference/cli/docker/>
