# 12 · Operations Runbook

Commands for deploying, verifying, operating and troubleshooting the platform. In the
examples, `$DOMAIN_NAME` is the domain configured in `srcs/.env`.

---

## Deploy from a fresh clone

```sh
make vm          # build the Debian image if needed, then boot the VM
make vm-ssh      # enter the VM
sudo -iu <user>  # switch to the project user
cd ~/inception
make             # generate secrets + .env → validate → build → start
make ps          # every service should be "Up (healthy)"
```

From a clean environment this requires no manual configuration: secrets are generated,
configuration is templated, and data directories are created.

---

## Verification checklist

### Edge and TLS
```sh
curl -sk -o /dev/null -w '%{http_code}\n' https://$DOMAIN_NAME/            # 200
curl -v http://$DOMAIN_NAME 2>&1 | tail -1                                  # connection refused
openssl s_client -connect $DOMAIN_NAME:443 -tls1_2 </dev/null 2>/dev/null | grep -E 'Protocol|Cipher'
openssl s_client -connect $DOMAIN_NAME:443 -tls1_3 </dev/null 2>/dev/null | grep -E 'Protocol|Cipher'
openssl s_client -connect $DOMAIN_NAME:443 -tls1_1 </dev/null              # handshake failure
docker ps --format '{{.Names}}\t{{.Ports}}'                                 # only nginx and ftp publish ports
```

### Images and build provenance
```sh
docker images | grep inception            # every tag is explicit, none is "latest"
grep -h '^FROM' srcs/requirements/*/Dockerfile srcs/requirements/bonus/*/Dockerfile | sort -u
```

### Network
```sh
docker network inspect inception --format '{{range .Containers}}{{.Name}} {{end}}'
docker exec wordpress getent hosts mariadb     # name resolution through the embedded DNS
```

### Storage
```sh
docker volume ls
docker volume inspect inception_mariadb --format '{{.Options.device}}'
docker volume inspect inception_wordpress --format '{{.Options.device}}'
```

### Database
```sh
docker exec -it mariadb mariadb -u root                     # Access denied (expected)
docker exec -it mariadb mariadb -u wp_dbuser -p wordpress   # password from secrets/db_password.txt
  > SELECT user_login FROM wp_users;
```

### Application
1. Open `https://$DOMAIN_NAME`: the site loads directly, with no installer.
2. Log in as the regular user and post a comment. It waits for moderation.
3. Log in as the administrator and approve the comment. Edit a page, and check the
   change appears on the site.

### Supporting services
```sh
docker exec wordpress wp redis status --allow-root --path=/var/www/html     # Connected
curl -u ftp_user:"$(cat secrets/ftp_password.txt)" ftp://$DOMAIN_NAME/        # lists the web root
curl -sk -o /dev/null -w '%{http_code}\n' https://$DOMAIN_NAME/adminer        # 200
curl -sk -o /dev/null -w '%{http_code}\n' https://$DOMAIN_NAME/portfolio/     # 200
curl -sk https://$DOMAIN_NAME/prometheus/-/healthy                            # Prometheus is Healthy
```

### Resilience
```sh
# Crash recovery: kill the process from outside Docker
sudo kill -9 "$(docker inspect -f '{{.State.Pid}}' nginx)"; sleep 5; docker ps --filter name=nginx

# Persistence: reboot the VM, start again, and check that the data is still there
sudo reboot
# after reboot:
cd ~/inception && make
```

---

## Day-2 operations

| Task | Command |
|---|---|
| Follow all logs | `make logs` |
| Logs for one service | `docker logs -f wordpress` |
| Shell in a service | `docker exec -it <service> sh` |
| Rebuild one service | `docker compose -f srcs/docker-compose.yml --env-file srcs/.env -p inception up -d --build nginx` |
| Reload NGINX after a config change | `docker exec nginx nginx -t && docker exec nginx nginx -s reload` |
| Resource usage | `docker stats` |
| Database backup | `docker exec mariadb sh -c 'mariadb-dump -u root -p"$(cat /run/secrets/db_root_password)" --all-databases' > backup-$(date +%F).sql` |
| Files backup | `sudo tar czf wp-$(date +%F).tgz -C $DATA_PATH wordpress` |
| Add a WordPress user | `docker exec wordpress wp user create bob bob@example.com --role=subscriber --allow-root --path=/var/www/html` |
| Change the site title | `docker exec wordpress wp option update blogname "New title" --allow-root --path=/var/www/html` |
| Full reset | `make re` (**destroys all data**) |

### Rotating a secret

Secrets are applied **at first initialization**. Changing a file in `secrets/` doesn't
change a password that is already stored in the database. To rotate one:

1. Change it in the service (for example `ALTER USER … IDENTIFIED BY …` in MariaDB,
   or `wp user update` in WordPress).
2. Write the same value to `secrets/<name>.txt`.
3. Recreate the services that read it (`make down && make`).

---

## Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| `make` fails with "domain does not resolve" | Missing `/etc/hosts` entry | Add `127.0.0.1 $DOMAIN_NAME` (in the VM) or `<vm-ip> $DOMAIN_NAME` (on the host) |
| `make secrets` refuses: "existing data detected" | Secrets lost but data kept | Restore `secrets/`, or `make fclean` to start over |
| A volume fails to mount: "no such file or directory" | Data directory missing | `make dirs` |
| wordpress stays `starting` / `unhealthy` | The DB isn't reachable or the credentials don't match | `docker logs wordpress`, `docker logs mariadb` |
| NGINX returns **502** on `/adminer`, `/portfolio/` or `/prometheus/` | That backend is down | `docker ps`. NGINX starts anyway thanks to dynamic resolution |
| NGINX returns "File not found." | `SCRIPT_FILENAME` path doesn't match the PHP container | Check the volume is mounted at `/var/www/html` in both containers |
| Browser certificate warning | Root CA not trusted on this machine | Import `${DATA_PATH}/certs/rootCA.crt` into the browser or OS trust store |
| FTP login works but `ls` hangs | Passive address/ports unreachable | Check `FTP_PASV_ADDRESS` and that `21000-21010` are published |
| Prometheus target **DOWN** | The service is really down, or a name or port is wrong | Prometheus UI → Status → Targets → error message |
| Container restarts in a loop | PID 1 exits (a daemonized process or a failing entrypoint) | `docker logs <c>`, `docker inspect <c> --format '{{.State.ExitCode}}'` |
| Not sure what Compose is actually doing | Interpolation or override confusion | `docker compose … config` |
