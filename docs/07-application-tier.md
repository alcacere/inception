# 07 · Application Tier: WordPress and PHP-FPM

## WordPress

**What it is.** The most widely deployed CMS, written in PHP. Content (posts, users,
comments, options) lives in a MySQL-compatible database, and code and media (core,
themes, plugins, uploads) live on disk.

**Why it is the workload here.** It is a realistic **stateful three-tier
application**: it needs a web server, an application runtime and a database, and it
has both database state and file state to persist. The infrastructure patterns apply
equally to a Django, Rails or Laravel application.

**Key files**
- `wp-config.php`: database connection, security salts and constants
  (`WP_REDIS_HOST`, …). Its presence is the "already installed" marker.
- `wp-content/`: themes, plugins and uploads. This is the user data that must persist.

---

## PHP-FPM

**What it is.** The FastCGI Process Manager: a daemon that keeps a **pool** of PHP
worker processes ready and speaks the FastCGI protocol on a TCP port or Unix socket.

**Why it is separate from the web server.** NGINX can't execute PHP. Running PHP in its
own container means:
- the web tier and the application tier **scale independently**;
- a compromised PHP process can't read NGINX's TLS keys, which are in a different
  container;
- each container stays small and single-purpose.

**Pool configuration** (`conf/www.conf` → `/etc/php84/php-fpm.d/www.conf`)

| Directive | Meaning |
|---|---|
| `listen = 9000` | Listen on all interfaces. The default `127.0.0.1:9000` would reject NGINX, which connects from another container |
| `user` / `group` | The UID the workers run as. It matches the owner of the shared volume |
| `pm = dynamic`, `pm.max_children`, … | Process management: how many workers to keep warm and the maximum to allow |
| `clear_env = no` | Workers can read the container's environment |
| `catch_workers_output = yes` | PHP errors go to `docker logs` |
| `security.limit_extensions = .php` | FPM refuses to execute anything that isn't a `.php` file, even if the web server forwards it |

The process runs in the foreground with `php-fpm84 -F`.

**References**
- FPM configuration: <https://www.php.net/manual/en/install.fpm.configuration.php>

---

## FastCGI

**What it is.** A binary protocol between a web server and an application server. It
replaced CGI, which spawned a new process **per request**. FastCGI keeps long-lived
workers and multiplexes requests over persistent connections.

**What travels on port 9000.** NGINX sends CGI variables (`SCRIPT_FILENAME`,
`REQUEST_METHOD`, `QUERY_STRING`, headers) plus the request body. PHP-FPM returns
response headers and body. This is **not HTTP**, which is why the health check uses a
FastCGI client (`cgi-fcgi`) instead of `curl`.

The same "web server → app-server protocol" pattern exists in other stacks: uWSGI for
Python, Puma behind NGINX for Ruby, and Unix sockets for Gunicorn.

**References**
- FastCGI specification: <https://fastcgi-archives.github.io/FastCGI_Specification.html>

---

## Automated, idempotent installation with WP-CLI

**What it is.** WordPress's official CLI (a PHP `.phar`). It can download core, write
`wp-config.php`, run the installer, and manage users, options and plugins, all without
a browser.

**Why.** A production deployment must never depend on someone clicking through a web
installer. The installer page is also a security risk: whoever reaches it first
"owns" the site.

### Entrypoint logic (`tools/entrypoint.sh`)

```
start
 ├─ the required secrets exist?           no → exit 1 (fail fast, clear message)
 ├─ wp-config.php exists?                 yes → skip to the final step
 │   no ↓  (first boot)
 │   wp core download
 │   wp config create   (DB host = mariadb:3306, credentials from secrets)
 │   wp core install    (URL https://${DOMAIN_NAME}, admin from env + secret)
 │   wp user create     (second, non-admin user)
 │   wp option update   (comment registration + moderation)
 │   wp post create     (seed content)
 │   wp config set WP_REDIS_*  +  wp plugin install redis-cache --activate  +  wp redis enable
 ├─ fix ownership and permissions (dirs 755, files 644, wp-config.php 640)
 └─ exec php-fpm84 -F       (PID 1)
```

**Why it is safe on every start.** All the one-time work is guarded by the
`wp-config.php` check. Restarting the container, rebuilding the image or rebooting the
VM all reuse the existing volume and database, so the install doesn't run again and
no data is lost. Making scripts **idempotent** like this is what makes automated
deployments safe to re-run.

**Security choices**
- The admin username is validated *before* deployment so it doesn't contain "admin"
  (the first username credential-stuffing bots try).
- Comments require registration and moderation, which blocks anonymous spam.
- The regular user gets the **least privileged role** that fits the use case (author).
- `wp-config.php` is `640`: readable by the PHP user, not world-readable.

**References**
- WP-CLI commands: <https://developer.wordpress.org/cli/commands/>
- `wp-config.php`: <https://developer.wordpress.org/advanced-administration/wordpress/wp-config/>
- Roles and capabilities: <https://wordpress.org/documentation/article/roles-and-capabilities/>
- Hardening WordPress: <https://developer.wordpress.org/advanced-administration/security/hardening/>
