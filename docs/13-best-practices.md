# 13 · Best Practices, Trade-offs and Lessons Learned

## Practices applied

### Build and supply chain
- [x] **Pinned base image** (`alpine:3.23`). No `latest` tags anywhere, and every built
      image has an explicit tag.
- [x] **No pre-built application images.** Every service is built from a Dockerfile,
      and `pull_policy: build` prevents accidental pulls.
- [x] **Minimal images:** `apk add --no-cache`, only the required packages,
      `.dockerignore` per build context.
- [x] **Checksum verification** for downloaded artifacts (Adminer: SHA-256, VM ISO:
      checksum).
- [x] **Cache-friendly layer ordering:** packages first, configuration last.

### Runtime
- [x] **One service per container, running as PID 1 in the foreground.** Signals are
      delivered, and logs go to stdout/stderr.
- [x] **Exec-form** `ENTRYPOINT`/`CMD`, and `exec "$@"` in every entrypoint.
- [x] **tini** (`init: true`) for the service that forks child processes.
- [x] **Health checks for every service**, describing real functionality rather than
      just "process exists".
- [x] **Health-gated startup ordering**, with no polling loops in scripts.
- [x] **Restart policy** for self-healing.
- [x] **Idempotent initialization:** restart, rebuild and reboot never re-install or
      lose data.

### Security
- [x] **A single public HTTP entry point** (443). All backends are private.
- [x] **TLS 1.2/1.3 only**, forward-secret AEAD ciphers, and port 80 closed.
- [x] **A private CA with name constraints.** Trusting the root can't be abused for
      other domains.
- [x] **Keys generated at runtime** and never baked into image layers.
- [x] **Secrets as files** (`/run/secrets`), granted per service, generated with a
      CSPRNG, mode `600`, git-ignored, and excluded from VM sync.
- [x] **No secrets in `ENV`/`ARG`**, so they don't appear in image history.
- [x] **Least privilege in the database:** the app user is limited to one schema, root
      requires a password (no unix_socket bypass), and default accounts are removed.
- [x] **Non-root processes** where possible (website, Prometheus, Blackbox, PHP-FPM
      workers, NGINX workers, MariaDB).
- [x] **Application hardening:** no "admin" usernames, moderated comments, dotfiles
      denied, `server_tokens off`, `security.limit_extensions`, `try_files $uri =404`
      before FastCGI.
- [x] **Monitoring chosen to avoid host access:** no Docker socket and no host mounts.
- [x] **VM hardening:** no root login, key-only SSH, a random single-use build password.

### Operations
- [x] **One-command lifecycle** through Make, for both the VM and the stack.
- [x] **Fail-fast validation** before anything starts.
- [x] **Protection against secret/data desync.**
- [x] **Durable data at a known path**, through named volumes.
- [x] **Log rotation** configured in the Docker daemon.
- [x] **Synthetic monitoring and alerting** on availability, TLS policy and
      certificate expiry.

---

## Design trade-offs

| Decision | Alternative | Why this choice |
|---|---|---|
| Alpine base | Debian slim, distroless | Smallest general-purpose base that still has a package manager and shell for debugging. Distroless would be smaller, but every service would need to be compiled or copied in |
| Build everything from source | Official images | Full understanding and control of each layer. In production, official or verified images plus scanning are usually the pragmatic choice |
| Compose | Kubernetes, Nomad | A single host doesn't need a scheduler. The concepts (services, probes, secrets, volumes) map directly onto Kubernetes |
| Bootstrap-mode DB initialization | Temporary background server + polling | No race condition, no network exposure during setup, no loop |
| Runtime certificate generation | Build-time `RUN openssl` | Keys never end up in an image |
| Private CA | Single self-signed certificate | Lets clients establish real trust, and name constraints limit the blast radius |
| Black-box monitoring | cAdvisor / node-exporter | No root-equivalent access, at the cost of per-container resource metrics |
| Redis without persistence | RDB/AOF + volume | A cache can be rebuilt, so persistence would only add I/O and storage |
| Single bridge network | Separate front-end/back-end networks | Simpler. Splitting networks (with `internal: true` for the DB tier) is the next hardening step |

---

## Known limitations and next steps

An honest list of what a production version would add:

**Security hardening**
- Add `cap_drop: [ALL]` with minimal `cap_add`, `security_opt: [no-new-privileges:true]`,
  and `read_only: true` with `tmpfs` for writable paths, on every service.
- Split the network: a front tier (nginx) and an `internal: true` back tier (mariadb,
  redis), so the database has no route to the internet.
- Put `/adminer` and `/prometheus/` behind `auth_basic` or an IP allowlist.
- Verify the WP-CLI phar against its published SHA-512 and pin its version.
- Make `wp-config.php` read the database and Redis passwords from `/run/secrets/` at
  runtime (`wp config set … --raw`) instead of storing them in the file.
- Replace plain FTP with SFTP or FTPS.
- Add HTTP security headers (HSTS, `X-Content-Type-Options`, `Referrer-Policy`, CSP).
- Scan images for CVEs (Trivy, Grype) and generate SBOMs.

**Reliability and operations**
- A scheduled backup container (`mariadb-dump` + archive of the files, with rotation),
  plus a tested restore procedure.
- Alertmanager to route alerts (email, chat), and Grafana dashboards.
- Resource limits (`deploy.resources.limits`) for every service.
- Centralized logging (Loki or ELK) with retention policies.

**Delivery**
- CI pipeline: ShellCheck, `hadolint`, `docker compose config` validation, image
  builds, and an end-to-end smoke test running the [runbook](12-operations-runbook.md)
  checks.
- Publish versioned images to a registry, and deploy by digest.
- Port to Kubernetes (Helm chart): Deployments/StatefulSets, Ingress with cert-manager,
  Secrets, PersistentVolumeClaims, readiness/liveness probes.
- Replace Vagrant with Terraform for cloud deployment, reusing the Packer image.

---

## Lessons learned

1. **A container is a process, not a machine.** Most container bugs (crash loops,
   ignored `docker stop`, missing logs) come from treating it like a VM.
2. **"Started" is not "ready".** Explicit health definitions remove an entire class of
   race conditions.
3. **Idempotency is the foundation of automation.** If a script isn't safe to run
   twice, it isn't safe to automate.
4. **Secrets need a lifecycle, not just a hiding place.** Generation, distribution,
   rotation and desync between the secret store and the data store all have to be
   handled.
5. **Every exposed port and every mount is a security decision.** The most effective
   hardening was *not* exposing or mounting things in the first place.
6. **Stateful services set the hard constraints.** Ownership, initialization and
   persistence of the database and the files took more design effort than any
   stateless service.
7. **Observe from the user's point of view.** Black-box probes found real
   misconfigurations (TLS versions, closed and open ports) that "container is running"
   checks would have missed.
8. **Build the whole path once by hand, then automate it.** Writing every Dockerfile
   and configuration from scratch is what makes it possible to debug production
   systems that were built by someone else.
