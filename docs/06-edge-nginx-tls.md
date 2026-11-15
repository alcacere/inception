# 06 · Edge Layer: NGINX and TLS

## NGINX

**What it is.** A high-performance, event-driven web server and reverse proxy. A
master process reads the configuration and supervises **worker** processes, and each
worker handles thousands of connections with non-blocking I/O.

**Role in this architecture.** NGINX is the platform's **single HTTP entry point**,
the same role an ingress controller, API gateway or cloud load balancer plays in
production:

- **TLS termination.** Encryption ends here, and backends speak plain protocols on the
  private network.
- **Static file serving** straight from the shared WordPress volume (read-only).
- **FastCGI gateway** to PHP-FPM for WordPress and Adminer.
- **Reverse proxy** to the internal HTTP services (the static website and Prometheus).
- **Policy enforcement:** dotfiles denied, version banner hidden, health endpoint.

### Routing table

| Location | Backend | Protocol |
|---|---|---|
| `= /healthz` | answered by NGINX itself (`200 OK`) | — |
| `/` | static file, or fallback to `/index.php?$args` | — |
| `~ \.php$` | `wordpress:9000` | FastCGI |
| `^~ /adminer` | `adminer:9000` | FastCGI |
| `/portfolio/` | `website:8080` | HTTP |
| `/prometheus/` | `prometheus:9090` | HTTP |
| `~ /\.` | `deny all` (`.git`, `.env`, `.htaccess`) | — |

### Configuration concepts

```nginx
server {
    listen 443 ssl;                      # TLS on the socket. There is no listen 80 anywhere
    server_name ${DOMAIN_NAME};          # matched against the Host header
    root /var/www/html;

    location / {
        try_files $uri $uri/ /index.php?$args;   # front-controller pattern ("pretty permalinks")
    }

    location ~ \.php$ {
        try_files $uri =404;                      # never pass non-existent scripts to PHP
        fastcgi_pass wordpress:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param HTTPS on;                   # tell PHP the original request was HTTPS
    }
}
```

- **Location matching order:** exact `=` → longest prefix with `^~` (skips regex
  checks) → regex `~` / `~*` in file order → longest plain prefix.
- **`SCRIPT_FILENAME`** tells PHP-FPM *which file to execute*. The path must exist
  **inside the PHP container**, which is why the WordPress volume is mounted at
  `/var/www/html` in both containers.
- **`try_files $uri =404`** in the PHP block blocks a classic attack: without it,
  `/uploads/evil.jpg/x.php` could make PHP execute an uploaded image.
- **Dynamic upstreams:** `resolver 127.0.0.11` plus `set $backend …; proxy_pass
  $backend;` makes NGINX resolve optional services per request. NGINX starts even if
  Adminer or Prometheus are down, and those routes return 502 until the service comes
  back.

### Configuration templating

The server block is a template rendered at container start:

```sh
envsubst '${DOMAIN_NAME}' < inception.conf.template > /etc/nginx/http.d/inception.conf
nginx -t        # fail fast on invalid config before starting
exec "$@"       # nginx -g 'daemon off;' becomes PID 1
```

Passing an explicit variable list to `envsubst` is essential. Otherwise NGINX's own
runtime variables (`$uri`, `$args`, `$host`) would be replaced with empty strings.

**Commands**
```sh
nginx -t        # validate
nginx -T        # dump the full effective configuration
nginx -s reload # apply changes without dropping connections
```

**References**
- NGINX documentation: <https://nginx.org/en/docs/>
- HTTP core module (`location`, `try_files`): <https://nginx.org/en/docs/http/ngx_http_core_module.html>
- FastCGI module: <https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html>
- Proxy module: <https://nginx.org/en/docs/http/ngx_http_proxy_module.html>
- WordPress on NGINX: <https://developer.wordpress.org/advanced-administration/server/web-server/nginx/>

---

## TLS

**What it is.** Transport Layer Security encrypts traffic and authenticates the
server. "SSL" is its long-deprecated predecessor. SSLv2/v3 are broken, and TLS 1.0
and 1.1 were formally deprecated by RFC 8996.

### Protocol policy

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-…-AES128-GCM-SHA256:ECDHE-…-AES256-GCM-SHA384:…;
ssl_prefer_server_ciphers on;
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 1d;
```

- **Only TLS 1.2 and 1.3.** Older versions are exposed to known attacks (POODLE,
  BEAST) and weak primitives.
- **ECDHE key exchange** gives **forward secrecy**: a future leak of the private key
  can't decrypt previously recorded traffic.
- **AEAD ciphers only (AES-GCM).** These provide authenticated encryption, with no
  CBC-mode padding oracles.
- **A session cache** lets returning clients resume sessions with a shorter handshake.

### The handshake (TLS 1.3, simplified)

1. **ClientHello**: supported versions, cipher suites, key share.
2. **ServerHello**: the chosen parameters, the server's key share, and the
   **certificate**.
3. The client **verifies the certificate chain** up to a trusted root, checks that the
   **SAN** matches the hostname, and checks the validity dates.
4. Both sides derive the same symmetric keys, and the rest of the traffic uses
   AES-GCM. TLS 1.3 completes this in **one round trip**.

**References**
- TLS 1.3, RFC 8446: <https://datatracker.ietf.org/doc/html/rfc8446>
- Deprecating TLS 1.0/1.1, RFC 8996: <https://datatracker.ietf.org/doc/html/rfc8996>
- Mozilla SSL configuration generator: <https://ssl-config.mozilla.org/>

---

## Public Key Infrastructure: a private two-tier CA

A plain self-signed certificate works, but browsers will always warn, and there is no
clean way to trust it. This project instead builds a minimal **private PKI**, the same
structure used for internal services in enterprises and service meshes:

```
Inception Local Root CA            (self-signed, 10 years, CA:TRUE)
  │  nameConstraints: permitted;DNS:${DOMAIN_NAME}
  ▼  signs
${DOMAIN_NAME} server certificate  (1 year, CA:FALSE, serverAuth)
```

### Generation, in the NGINX entrypoint and only if missing

```sh
# 1. Root CA
openssl req -x509 -new -nodes -days 3650 \
  -keyout rootCA.key -out rootCA.crt \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -addext "nameConstraints=critical,permitted;DNS:${DOMAIN_NAME}"

# 2. Server key + certificate signing request (CSR)
openssl req -new -nodes -keyout inception.key -out inception.csr -subj "/CN=${DOMAIN_NAME}"

# 3. CA signs the CSR, with leaf-certificate extensions
openssl x509 -req -in inception.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial \
  -days 365 -out inception.crt -extfile - <<EOF
subjectAltName=DNS:${DOMAIN_NAME}
basicConstraints=critical,CA:FALSE
keyUsage=digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
EOF
```

### Design decisions

| Decision | Reason |
|---|---|
| **Generated at runtime, not at build time** | A key created in a `RUN` step is baked into an image layer that anyone with the image can extract. Runtime generation keeps keys out of images entirely |
| **Generated only if missing** | Idempotent. The certificate's fingerprint stays stable across restarts, so clients don't see a new certificate every time |
| **Stored in the `certs` volume** | Survives container rebuilds |
| **Name constraints on the root** | Even if the root CA key leaked, it could **only** sign certificates for this one domain. Trusting it can't be abused to intercept other sites. This is the key safety property of a private root that gets installed in a trust store |
| **SAN set explicitly** | Browsers validate the Subject Alternative Name, not the CN |
| **`CA:FALSE` + `serverAuth` on the leaf** | The server certificate can't be used to sign other certificates or to authenticate clients |
| **Key files `chmod 600`** | Only the owner can read them |

After `make up`, the root certificate is copied into the VM's system trust store
(`update-ca-certificates`), and the VM's browser trusts it through policy, so the site
loads with a valid padlock.

### Verifying the TLS policy

```sh
openssl s_client -connect $DOMAIN_NAME:443 -tls1_2 </dev/null   # handshake OK
openssl s_client -connect $DOMAIN_NAME:443 -tls1_3 </dev/null   # handshake OK
openssl s_client -connect $DOMAIN_NAME:443 -tls1_1 </dev/null   # handshake failure
curl -v http://$DOMAIN_NAME                                      # connection refused
openssl x509 -in rootCA.crt -noout -text | grep -A1 "Name Constraints"
```

**References**
- `openssl req`: <https://docs.openssl.org/3.0/man1/openssl-req/>
- `openssl x509`: <https://docs.openssl.org/3.0/man1/openssl-x509/>
- X.509 extensions: <https://docs.openssl.org/3.0/man5/x509v3_config/>
- Name constraints, RFC 5280 §4.2.1.10: <https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.10>
