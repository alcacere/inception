# 05 · Configuration, Secrets, Networking and Storage

This page covers four architectural decisions that come up in almost every
containerized system. Each is presented as a comparison, because understanding the
trade-off matters more than knowing the syntax.

---

## 1. Virtual machines vs containers

| | Virtual machine | Container |
|---|---|---|
| Virtualizes | Hardware (CPU, RAM, disk, NIC) | The operating system (isolated processes) |
| Kernel | Its own guest kernel | Shares the host kernel |
| Startup | Seconds to minutes (full boot) | Milliseconds (process start) |
| Footprint | Gigabytes | Megabytes |
| Isolation | Strong (hypervisor boundary) | Weaker (a kernel exploit can escape) |
| Density | A handful per host | Dozens to hundreds per host |
| Portability | Tied to a hypervisor format | Any OCI runtime on a compatible kernel |
| Runs other OSes | Yes | No (Linux containers need a Linux kernel) |

**They are complementary, not competing.** This project uses both, the same way
public clouds do: VMs give a strong tenant boundary and a disposable host, and
containers give fast, dense, per-service packaging inside it. A Kubernetes cluster on
EC2 instances is the same pattern at scale.

---

## 2. Secrets vs environment variables

### Environment variables
- Visible in `docker inspect` (`Config.Env`), `docker exec … env` and
  `/proc/<pid>/environ`.
- **Inherited by every child process**, and often dumped into logs, crash reports and
  debug pages.
- Baked permanently into image history if set with `ENV`.
- Suitable for **non-sensitive configuration**: domain, database name, usernames,
  ports, feature flags.

### Docker secrets
- Declared at the top level and **granted per service**. A service only sees the
  secrets it lists.
- Mounted as **read-only files** at `/run/secrets/<name>`. They don't appear in
  `docker inspect`.
- In standalone Compose they are implemented as bind-mounted files. In Swarm they are
  also encrypted at rest and held in memory (tmpfs). It helps to know this difference
  when moving to an orchestrator.

### How this project splits them

| Data | Storage | Versioned? |
|---|---|---|
| Domain, DB name, usernames, emails, ports, certificate subject | `srcs/.env` | No (the `.env.example` template is) |
| DB root/user passwords, WordPress admin/user passwords, Redis and FTP passwords | `secrets/*.txt` → `/run/secrets/*` | No, never |

Secrets are generated with `openssl rand -base64 24` under `umask 077`, so the files
are owner-only (mode `600`). Entrypoints read them at startup
(`DB_PASSWORD=$(cat /run/secrets/db_password)`), and where possible `unset` the
variable once it has been used.

**Professional parallel:** Kubernetes Secrets mounted as volumes, HashiCorp Vault
agents writing to a tmpfs, and AWS Secrets Manager CSI drivers all use this
"secret as a file, never in the image or the code" model.

**References**
- Compose secrets: <https://docs.docker.com/compose/how-tos/use-secrets/>
- Swarm secrets internals: <https://docs.docker.com/engine/swarm/secrets/>
- Twelve-Factor config: <https://12factor.net/config>

---

## 3. Docker bridge network vs host network

### User-defined bridge (used here)
- Docker creates a virtual switch (a Linux bridge) and connects each container to it
  with a veth pair and a private IP.
- An **embedded DNS server** (`127.0.0.11`) resolves containers **by service name**:
  `mariadb:3306`, `wordpress:9000`. No IP addresses are hard-coded anywhere.
- Only the ports listed under `ports:` are reachable from outside, through NAT
  (iptables/nftables). Everything else stays private.
- The legacy `--link` mechanism existed because the *default* bridge has no DNS. With a
  user-defined network it is obsolete.

### Host network (`network_mode: host`)
- The container shares the host's network stack directly.
- No isolation: every port the process opens is exposed on the host, port conflicts
  are possible, and service-name DNS is lost.
- It is only justified for special cases (high-performance networking, some network
  tools), never for an application stack like this one.

**In one sentence:** *the bridge network is a private virtual LAN for the stack.
Services talk to each other by name, and only NGINX (and FTP) have a door open to the
outside.*

**Implementation detail:** NGINX uses `resolver 127.0.0.11` together with variables in
`proxy_pass` / `fastcgi_pass` for the optional backends (Adminer, website,
Prometheus). Upstream names are then resolved per request instead of once at startup,
so NGINX still starts if one of those services is down.

**References**
- Networking overview: <https://docs.docker.com/engine/network/>
- Bridge driver: <https://docs.docker.com/engine/network/drivers/bridge/>
- Compose networking: <https://docs.docker.com/compose/how-tos/networking/>

---

## 4. Named volumes vs bind mounts

### Bind mount (`- /host/path:/container/path`)
- Mounts an arbitrary host path. It is managed by you, not by Docker.
- Depends on the host's directory layout, UIDs and permissions, and doesn't show up in
  `docker volume ls`.

### Named volume (`- mariadb:/var/lib/mysql` + a top-level `volumes:` entry)
- Storage **managed by Docker**: listed, inspected and removed through the volume API.
- Its lifecycle is independent of any container. It can be shared between services
  and backed by different drivers (local, NFS, cloud block storage).
- If an empty volume is mounted over an image path that has content, Docker copies
  that content into it on first use.

### The hybrid used here: named volumes stored at a chosen host path

The requirement is to have the data in a known, inspectable host directory
(`${DATA_PATH}`) **and** managed through Docker's volume API. The `local` driver
supports this through bind options:

```yaml
volumes:
  mariadb:
    name: inception_mariadb
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ${DATA_PATH}/mariadb
```

- It **is** a named volume: it appears in `docker volume ls`, and
  `docker volume inspect` shows the `device` path.
- Under the hood the local driver performs a `mount --bind`, so the target directory
  **must exist before** `up`. The `make dirs` target creates it.

**Side effect to plan for: ownership.** Because the data lives in a real host
directory, the container sees the host's owner and permissions. A `chown` in the
Dockerfile doesn't affect it. This project handles it at runtime:
- MariaDB's entrypoint `chown`s its data directory to `mysql` before initializing.
- PHP-FPM and the FTP user share the same UID (`1000`) on the `wordpress` volume, so
  files uploaded through FTP can be written by WordPress. The WordPress entrypoint
  sets directories to `755` and files to `644`, so NGINX can read them through its
  read-only mount.
- The Makefile sets the Prometheus directory's ownership to the UID of the
  `prometheus` user in the image.

**Professional parallel:** the same choice comes up in Kubernetes as `hostPath` vs
PersistentVolumes, and in cloud environments as instance storage vs managed block
volumes.

**References**
- Volumes: <https://docs.docker.com/engine/storage/volumes/>
- Bind mounts: <https://docs.docker.com/engine/storage/bind-mounts/>
- `docker volume create` driver options: <https://docs.docker.com/reference/cli/docker/volume/create/>
