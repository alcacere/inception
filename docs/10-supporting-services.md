# 10 · Supporting Services

The core three tiers serve the application. A realistic hosting platform also needs a
cache, a way to move files, a database admin tool, and a place for static content.
Each of these services gets its own Dockerfile and its own container, and a volume only
when it actually holds state.

**Design principle:** every web UI goes through the **same TLS entry point** (NGINX on
443). Backends publish no ports. FTP is the only exception, because its protocol
can't be carried through an HTTP proxy.

---

## Redis: object cache

**What it is.** An in-memory key-value store, used here as WordPress's **persistent
object cache**.

**Why.** WordPress repeats many identical database queries on every page load. By
default its object cache only lives for one request. With Redis behind it, results are
reused across requests, which reduces load on MariaDB and lowers response time. The
same cache-aside pattern sits in front of most production databases.

**Integration**
- PHP extension `php84-pecl-redis` in the WordPress image.
- The **Redis Object Cache** plugin installs the `object-cache.php` drop-in.
- `wp-config.php` constants: `WP_REDIS_HOST=redis`, a password from the secret, short
  timeouts, and `WP_REDIS_GRACEFUL=true`. If Redis is down, WordPress falls back to
  the database instead of failing. **The cache is an optimization, not a dependency.**

**Configuration** (`redis.conf.template`, rendered at startup)

| Setting | Reason |
|---|---|
| `requirepass ${REDIS_PASSWORD}` + `protected-mode yes` | Authentication is required, even on a private network (defense in depth) |
| `maxmemory 128mb` + `maxmemory-policy allkeys-lru` | Bounded memory. The least-recently-used keys are evicted, which is the correct behavior for a cache |
| `save ""` + `appendonly no` | No persistence: a cache can be rebuilt, so it needs **no volume** |
| `daemonize no` | Foreground, PID 1 |

The rendered configuration is `chmod 600`, and the password variable is `unset` after
rendering.

**Observing it**
```sh
docker exec wordpress wp redis status --allow-root --path=/var/www/html
docker exec redis sh -c 'redis-cli -a "$(cat /run/secrets/redis_password)" --no-auth-warning INFO stats'
docker exec redis sh -c 'redis-cli -a "$(cat /run/secrets/redis_password)" --no-auth-warning MONITOR'
```

**References**
- Redis configuration: <https://redis.io/docs/latest/operate/oss_and_stack/management/config/>
- Eviction policies: <https://redis.io/docs/latest/develop/reference/eviction/>
- Redis security: <https://redis.io/docs/latest/operate/oss_and_stack/management/security/>
- Redis Object Cache plugin: <https://wordpress.org/plugins/redis-cache/>

---

## FTP (vsftpd): file access to the site

**What it is.** FTP (RFC 959) uses **two channels**: a *control* connection on port 21
for commands, and a separate *data* connection per transfer. In **passive mode** the
server opens a port from a configured range and tells the client to connect to it.
**vsftpd** is a minimal FTP server designed with security in mind.

**Why.** It is the traditional hosting workflow for uploading themes, plugins and
media directly into the site's files. The container mounts the same `wordpress` volume.

**Configuration highlights**

| Setting | Reason |
|---|---|
| `anonymous_enable=NO`, `local_enable=YES` | Only authenticated local users |
| `chroot_local_user=YES` + `local_root=/var/www/html` | The user is jailed in the web root |
| `pasv_min_port=21000`, `pasv_max_port=21010` | A small, fixed passive range that can be published |
| `pasv_address=${FTP_PASV_ADDRESS}` | **The NAT problem:** without it, the server tells clients to connect to its private container IP, which they can't reach |
| `background=NO` | Foreground, PID 1 |
| `seccomp_sandbox=NO` | vsftpd's own seccomp filter conflicts with Docker's |
| `init: true` (Compose) | vsftpd forks a process per session, so tini reaps them |

The FTP user is created with **UID 1000**, the same as PHP-FPM, so uploaded files are
writable by WordPress. Its password comes from a secret (`chpasswd`), and the variable
is unset afterwards.

> **Known limitation:** plain FTP sends credentials in clear text. In production, use
> **FTPS** (`ssl_enable=YES`) or, better, SFTP. This setup is suitable for a private
> network only.

**References**
- `vsftpd.conf`: <https://security.appspot.com/vsftpd/vsftpd_conf.html>
- RFC 959: <https://datatracker.ietf.org/doc/html/rfc959>
- Active vs passive FTP: <https://slacksite.com/other/ftp.html>

---

## Adminer: database administration UI

**What it is.** A single-file PHP database manager (a lightweight phpMyAdmin
alternative).

**Implementation**
- Its own PHP-FPM container (`pm = ondemand`: no idle workers when nobody is using it).
- The file is downloaded at a **pinned version** and **verified by SHA-256**, then made
  read-only (`chmod 444`).
- NGINX routes `/adminer` to it with `fastcgi_pass adminer:9000` and a fixed
  `SCRIPT_FILENAME`, so no other path can be executed.
- It connects to `mariadb` by service name, using the application user's credentials.

**Security consideration.** A database admin UI is a high-value target. It is exposed
only through TLS and never on its own port. A hardened deployment would also add
`auth_basic` or an IP allowlist (see [13](13-best-practices.md)).

**Reference:** <https://www.adminer.org/>

---

## Static website

**What it is.** A static HTML/CSS site served as-is, with no server-side code.

**Implementation**
- **darkhttpd**, a tiny single-binary static server, running as a non-root user
  (`USER www`) on port 8080.
- Reverse-proxied by NGINX at `/portfolio/`, so it inherits TLS from the edge.

**Lesson.** Static content doesn't need an application runtime. Serving it from a
minimal, unprivileged server (or a CDN) is cheaper and has a much smaller attack
surface.

**Reference:** darkhttpd: <https://github.com/emikulic/darkhttpd>
