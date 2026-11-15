# 08 · Data Tier: MariaDB

## What it is

A relational SQL database server, the community fork of MySQL and wire-compatible
with it. The server binary is `mariadbd`, the client is `mariadb`, and the admin tool
is `mariadb-admin`.

## Running a database in a container

Databases are the hardest workload to containerize, because containers are designed
to be disposable and data isn't. The pattern used here is the same one the official
database images follow:

1. **Data directory on durable storage:** `/var/lib/mysql` is the `mariadb` named volume.
2. **First start (empty volume):** create the system tables, secure the server, and
   create the application database and user.
3. **Every start:** `exec mariadbd` in the foreground as PID 1.

The first-start check is simply whether `/var/lib/mysql/mysql` (the system schema)
exists.

---

## Initialization without a temporary background server

A common but fragile approach is to start the server in the background, poll until it
answers, run the SQL, stop it, and then start it again in the foreground. That adds a
race condition, a polling loop and a second process to manage.

This project uses **bootstrap mode** instead:

```sh
mariadb-install-db --user=mysql --datadir=/var/lib/mysql \
                   --auth-root-authentication-method=normal --skip-test-db

mariadbd --user=mysql --bootstrap <<EOF
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY '${DB_ROOT_PASSWORD}';
DELETE FROM mysql.global_priv WHERE User='' OR (User='root' AND Host != 'localhost');
CREATE DATABASE IF NOT EXISTS \`${MYSQL_DATABASE}\`;
CREATE USER IF NOT EXISTS '${MYSQL_USER}'@'%' IDENTIFIED BY '${DB_PASSWORD}';
GRANT ALL PRIVILEGES ON \`${MYSQL_DATABASE}\`.* TO '${MYSQL_USER}'@'%';
FLUSH PRIVILEGES;
EOF

exec mariadbd     # the real server, PID 1
```

`--bootstrap` reads SQL from stdin, runs it **with networking disabled**, and exits.
There is no window where a half-configured server accepts connections, and no polling
loop. `FLUSH PRIVILEGES` comes first because the grant tables aren't loaded yet in
bootstrap mode.

---

## Security hardening

| Measure | Why |
|---|---|
| `--auth-root-authentication-method=normal` | By default `root@localhost` uses the **unix_socket** plugin: anyone who is OS-root inside the container logs in **without a password**. This forces password authentication |
| Remove anonymous users and remote root | Removes the classic default accounts that attackers try first (the same thing `mariadb-secure-installation` does) |
| `--skip-test-db` | No world-accessible `test` database |
| Application user limited to **one database** | **Least privilege.** If WordPress is compromised, other databases are out of reach |
| `'user'@'%'` host pattern | Accepts connections from any container on the network. That is acceptable because port 3306 is **never published** and only reachable inside the bridge |
| Credentials only from `/run/secrets/` | Never in the image, the environment or Git |

A useful check: `docker exec -it mariadb mariadb -u root` must answer **Access denied**.

---

## Server configuration

`conf/mariadb-server.cnf` replaces Alpine's default file:

```ini
[mariadbd]
skip-networking = 0              # Alpine's default disables TCP entirely
bind-address    = 0.0.0.0        # listen on the container's interface, not just loopback
port            = 3306
datadir         = /var/lib/mysql
socket          = /run/mysqld/mysqld.sock
character-set-server = utf8mb4   # full Unicode, including emoji (4-byte UTF-8)
collation-server     = utf8mb4_unicode_ci
innodb_buffer_pool_size = 256M   # InnoDB's main memory cache
```

`innodb_buffer_pool_size` is the most important performance setting in MySQL/MariaDB.
On a dedicated database server it is typically 50–75% of RAM. Here it is sized for a
shared VM.

---

## Operating the database

```sh
docker exec -it mariadb mariadb -u root                 # must fail
docker exec -it mariadb mariadb -u root -p              # prompts for the password
docker exec -it mariadb mariadb -u "$MYSQL_USER" -p "$MYSQL_DATABASE"
  > SHOW TABLES;
  > SELECT user_login FROM wp_users;
  > SELECT comment_author, comment_approved FROM wp_comments;

# Logical backup / restore
docker exec mariadb sh -c 'mariadb-dump -u root -p"$(cat /run/secrets/db_root_password)" --all-databases' > backup.sql
docker exec -i mariadb sh -c 'mariadb -u root -p"$(cat /run/secrets/db_root_password)"' < backup.sql
```

## References
- `mariadb-install-db`: <https://mariadb.com/kb/en/mariadb-install-db/>
- `mariadbd` options (`--bootstrap`): <https://mariadb.com/kb/en/mariadbd-options/>
- unix_socket authentication: <https://mariadb.com/kb/en/authentication-plugin-unix-socket/>
- `CREATE USER` / `GRANT`: <https://mariadb.com/kb/en/create-user/> · <https://mariadb.com/kb/en/grant/>
- InnoDB buffer pool: <https://mariadb.com/kb/en/innodb-buffer-pool/>
- `mariadb-dump`: <https://mariadb.com/kb/en/mariadb-dump/>
