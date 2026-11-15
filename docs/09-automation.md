# 09 · Automation: Shell Scripting and GNU Make

Automation glues the platform together. The goal is that **every operation is one
command, safe to repeat, and fails early with a clear message**.

---

## GNU Make as the operator interface

**What it is.** A build-automation tool. A `Makefile` declares **targets**, their
**prerequisites**, and **recipes** (shell commands indented with a TAB).

**Why use it for infrastructure.** Make gives a self-documenting, dependency-aware
command surface. Anyone who clones the repository runs `make` and gets a working
stack, without reading a wiki or remembering flags.

### Target graph

```
all ─► up ─► dirs                        create ${DATA_PATH}/* with correct ownership
           └► check ─► secrets           generate missing secrets + .env from template
                     └► check-env.sh     validate configuration before touching Docker
           └► docker compose up -d --build
           └► trust the root CA in the VM's system store
```

| Target | Purpose |
|---|---|
| `make` / `make up` | Validate, build and start everything |
| `make down` / `stop` / `start` | Lifecycle control |
| `make ps` / `logs` | Status and log streaming |
| `make clean` | Remove containers and locally built images |
| `make fclean` | Also remove volumes, all images, and the data on disk |
| `make re` | `fclean` then `all`: a full rebuild from zero |
| `make vm`, `vm-ssh`, `vm-rsync`, `vm-destroy`, … | VM lifecycle (see [02](02-infrastructure-as-code.md)) |

### Make concepts used

- **`.PHONY`** marks targets that aren't files, so they always run.
- **`?=`** sets an overridable default: `make LOGIN=someone` changes the data path
  without editing the file.
- **`:=`** assigns immediately (used for the `COMPOSE` command line).
- Each recipe line runs in a **new shell**. Use `\` for continuation and `$$` to pass a
  literal `$` to the shell.
- **`@`** hides the command echo, and `|| true` marks a step as best-effort.

**References**
- GNU Make manual: <https://www.gnu.org/software/make/manual/make.html>
- Phony targets: <https://www.gnu.org/software/make/manual/make.html#Phony-Targets>

---

## POSIX shell

**What it is.** The portable Unix shell language. On Alpine, `/bin/sh` is BusyBox
`ash`, with no bash. Writing **POSIX sh** (no `[[ ]]`, no arrays, `.` instead of
`source`) makes scripts run on any Unix-like system.

### Defensive scripting

| Construct | Purpose |
|---|---|
| `set -e` | Exit on the first failing command, so a half-configured container never keeps running |
| `set -u` | Treat undefined variables as errors, which catches typos and missing configuration |
| `exec "$@"` | Hand over to CMD so the service becomes PID 1 |
| `if [ "$1" != "mariadbd" ]; then exec "$@"; fi` | Skip setup when the container runs a different command (`docker run img sh` for debugging) |
| `${VAR:-default}` | Use a fallback value |
| `"$@"` (quoted) | Preserve each argument exactly, including spaces |
| `<<EOF … EOF` | A heredoc: multi-line SQL or configuration with variable expansion |
| `umask 077` | Files created afterwards are owner-only |
| `>&2` | Errors go to stderr, so they show up properly in logs |

### Idempotency

Every script must give the same result whether it runs once or a hundred times:

| Script | Guard |
|---|---|
| MariaDB entrypoint | `[ ! -d /var/lib/mysql/mysql ]` → initialize |
| WordPress entrypoint | `[ ! -f wp-config.php ]` → install |
| NGINX entrypoint | `[ ! -f inception.crt ]` → generate certificates |
| FTP entrypoint | `id "$FTP_USER"` → create the user only if missing |
| `generate-secrets.sh` | `[ ! -s file ]` → generate only missing secrets |
| `cluster-setup.sh` | `readlink` check → don't re-link what is already linked |

Idempotency is what makes `restart`, `reboot`, `make re` and CI re-runs safe. It is
the same property Ansible, Terraform and Kubernetes controllers depend on.

### Bounded waiting

If a script ever needs to wait for something, the loop must have an **upper bound**
(a retry counter or timeout) so it always terminates. This project avoids waiting in
scripts altogether: Compose health checks and `depends_on: service_healthy` handle
readiness declaratively (see [04](04-orchestration-compose.md)).

### Configuration templating with `envsubst`

```sh
envsubst '${REDIS_PORT} ${REDIS_PASSWORD}' < redis.conf.template > redis.conf
chmod 600 redis.conf
unset REDIS_PASSWORD
```

Always pass the explicit list of variables, so that `$` signs that belong to the
target format (NGINX variables, for example) are left alone.

**References**
- POSIX Shell Command Language: <https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html>
- ShellCheck (static analysis for shell scripts): <https://www.shellcheck.net/>
- envsubst: <https://www.gnu.org/software/gettext/manual/html_node/envsubst-Invocation.html>

---

## Secret generation (`generate-secrets.sh`)

```sh
umask 077
openssl rand -base64 24 | tr -d '\n' > "secrets/${name}.txt"
```

- Six secrets are generated with a CSPRNG, each with 192 bits of entropy.
- Existing secrets are **never overwritten**.
- **Desync protection:** if persistent data already exists (an initialized database
  or an installed WordPress) but secrets are missing, the script **refuses** to
  generate new ones. New passwords wouldn't match the ones stored in the database, and
  the services would fail with confusing authentication errors. Instead it tells the
  operator to restore the secrets or wipe the data.
- `srcs/.env` is created from `.env.example` if it is missing.

**Reference:** `openssl rand`: <https://docs.openssl.org/3.0/man1/openssl-rand/>

---

## Pre-flight validation (`check-env.sh`)

Before Docker is touched, the configuration is validated:

1. `srcs/.env` exists, and every required variable is present and **non-empty**.
2. Every required secret file exists and is non-empty.
3. **Policy:** the WordPress admin username doesn't contain "admin" (case-insensitive).
4. **Policy:** the domain matches the expected naming convention.
5. **Environment:** the domain resolves (`getent hosts`), so a missing `/etc/hosts`
   entry is reported clearly instead of showing up later as a TLS or connection error.

This is the **"fail fast"** principle: catch problems where they are cheap to
diagnose. Production equivalents include schema validation of configuration, policy
as code (OPA, Conftest), and pre-deploy checks in CI.

---

## Developer-environment portability (`cluster-setup.sh`)

On shared workstations, where the home directory is on network storage with quotas,
VM disks and caches would quickly fill it. The script detects a local scratch
partition and transparently redirects VirtualBox's machine folder, `~/.vagrant.d` and
Packer's cache there with symlinks. It migrates existing data safely and is a no-op
when no such partition exists.

This kind of tooling, which adapts to the environment so the main workflow stays a
single command, is a typical platform-engineering concern.
