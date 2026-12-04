# CI/CD task notes: Nginx (Blocks 1 to 5)

These are my notes for the Nginx part of the "Nginx & CI/CD + Real-Time Project" task. For each block I wrote what I learned first, then the hands-on commands I ran, with what each command does and why I used it. The GitHub Actions and project sections are added below as I finish them.

Setup used in all blocks:
- ShopLite stack in `docker/` (nginx, Flask app, PostgreSQL), with the app scaled to 3 replicas from Block 3.
- A separate practice Nginx container named `nginx-practice` (image `nginx:alpine`), published on port 8092 (HTTP) and 8443 (HTTPS). Port 8080 is used by Jenkins, so I avoided it.
- Practice files live in `cicd/nginx-practice/` (`conf.d/`, `sites/`, `certs/`). The `certs/` folder is ignored by Git.

---

# Block 1: How Nginx works

## What I learned

**Master and worker processes.** Nginx starts one master process and several worker processes. The master runs as root, reads the config, opens the ports and starts and stops the workers. The workers run as the `nginx` user and handle the requests. One worker serves thousands of connections at once. `worker_processes auto;` means one worker per CPU core.

**Config structure.** The config is boxes inside boxes:
```
main (global settings)
├── events { }          how connections are handled
└── http { }            everything about web traffic
    └── server { }      one website
        └── location { } how one URL path is handled
```
Settings in an outer box are inherited by the inner ones. A directive ends with `;`, a block uses `{ }`, and `include /etc/nginx/conf.d/*.conf;` pulls other files into `http`.

**`listen`.** The port (and optionally the address) a server block answers on, for example `listen 80;`, `listen 443 ssl;`, or `listen 80 default_server;`.

**`server_name`.** Nginx reads the `Host` header of the request and picks the server block with the matching name. This is how one Nginx on one port serves many sites. The order is: exact name, wildcard at the start, wildcard at the end, regex, and then the default server.

**`root` and `index`.** `root` is the base folder: the file path is `root` plus the URL path. `alias` replaces the matched location prefix instead of adding to it. `index index.html;` is the file served when the URL is a folder.

**`try_files`.** Checks the listed paths in order and serves the first that exists, with the last item as the fallback. `try_files $uri $uri/ =404;` tries the file, then the folder, then returns 404.

**`nginx -t` and reload.** `nginx -t` tests the config (syntax, included files, certificate files) without touching the running server, and `nginx -T` also prints the full loaded config. `nginx -s reload` starts new workers with the new config and lets the old ones finish their requests. If the new config is invalid, the reload is refused and the old config keeps serving. A restart stops everything first, so there is a short outage.

## Hands-on: two sites from one Nginx

**1. Create the folders and two small pages**
```bash
git switch -c feature/nginx-practice
mkdir -p cicd/nginx-practice/{conf.d,sites/shop,sites/admin}
echo '<h1>ShopLite Shop site</h1>' > cicd/nginx-practice/sites/shop/index.html
echo '<h1>ShopLite Admin site</h1>' > cicd/nginx-practice/sites/admin/index.html
```
Why: one branch per task, and two different pages let me see which site Nginx picked.

**2. Write the config with two server blocks**
```nginx
server {
    listen 80;
    server_name shop.local;
    root /usr/share/nginx/sites/shop;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name admin.local;
    root /usr/share/nginx/sites/admin;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```
Why: both blocks listen on port 80, and only `server_name` tells them apart.

**3. Run Nginx in Docker with my files**
```bash
docker run -d --name nginx-practice -p 8092:80 \
  -v $PWD/cicd/nginx-practice/conf.d:/etc/nginx/conf.d:ro \
  -v $PWD/cicd/nginx-practice/sites:/usr/share/nginx/sites:ro \
  nginx:alpine
```
Why: `-p 8092:80` publishes container port 80 on my port 8092, and `-v ...:ro` mounts my folders read-only, so I edit on my machine and Nginx sees the change.

**4. Map the names to my machine and test**
```bash
echo "127.0.0.1 shop.local admin.local" >> /etc/hosts
docker exec nginx-practice nginx -t
curl http://shop.local:8092
curl http://admin.local:8092
```
Why: `/etc/hosts` makes the two names point to 127.0.0.1. `nginx -t` checks the config. The two `curl` commands show two different pages from the same Nginx on the same port, so `server_name` works.

**5. See the master and worker processes**
```bash
docker exec nginx-practice ps
docker exec nginx-practice nginx -s reload
docker exec nginx-practice ps
docker exec nginx-practice nginx -T | grep -nE "^\s*(http|server|location|include|listen|server_name)"
```
Why: `ps` shows one master process and several workers. After a reload, the master keeps its PID and the workers get new PIDs. The `grep` prints the config structure.

---

# Block 2: Reverse proxy

## What I learned

**Reverse proxy.** Nginx sits in front of the app. The browser talks to Nginx, Nginx forwards the request to the app and returns the answer. In ShopLite, Nginx sends `/api/` to the Flask app on port 5000.

**`proxy_pass`.** Says where to send the request. The trailing slash changes the path the app receives: `proxy_pass http://app:5000;` keeps the URL unchanged (`/api/products` stays `/api/products`), while `proxy_pass http://app:5000/;` replaces the matched prefix (`/api/products` becomes `/products`).

**`proxy_set_header`.** By default the app does not learn who the visitor is. These headers pass the details:
- `Host $host`: the name the visitor used.
- `X-Real-IP $remote_addr`: the IP of the client that connected to Nginx.
- `X-Forwarded-For $proxy_add_x_forwarded_for`: the chain of IPs the request passed through (the client IP is appended to what the client sent).
- `X-Forwarded-Proto $scheme`: `http` or `https`.

Without them, the app's logs show only Nginx's own address, so I can't see who visited. A client can send a fake `X-Forwarded-For`, so the app should trust it only when the request comes from my own Nginx.

**Timeouts.** `proxy_connect_timeout` is the time to open the connection to the app, `proxy_send_timeout` the time to send the request, and `proxy_read_timeout` the time to wait for the response (all default to 60 seconds). If the app refuses the connection, Nginx answers 502 Bad Gateway. If a timeout runs out, it answers 504 Gateway Time-out.

**Location matching order.**
1. An exact match (`location = /ping`) wins at once.
2. Otherwise Nginx finds the longest prefix match. If that prefix is written `^~`, it wins and regexes are skipped.
3. Otherwise it tests the regex locations (`~` case-sensitive, `~*` case-insensitive) in file order, and the first match wins.
4. If no regex matches, the longest prefix is used.

## Hands-on: proxy `/api/` to the ShopLite app and log the real client IP

**1. Put the practice Nginx on the ShopLite network**
```bash
git switch -c feature/nginx-proxy
docker network connect docker_frontend nginx-practice
docker network inspect docker_frontend --format '{{range .Containers}}{{.Name}} {{end}}'
```
Why: `nginx-practice` is a separate container, so it cannot reach the app by default. On the `docker_frontend` network it finds the app by the name `app`. The second command lists the containers on that network.

**2. Write the proxy config**
```nginx
server {
    listen 80;
    server_name shop.local;
    root /usr/share/nginx/sites/shop;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # exact match: answered by Nginx itself
    location = /api/ping {
        add_header X-Matched exact always;
        default_type text/plain;
        return 200 "pong\n";
    }

    # prefix match: proxied to the ShopLite app
    location /api/ {
        proxy_pass http://app:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        add_header X-Matched prefix always;
    }

    # regex match: any URL ending in .json
    location ~ \.json$ {
        add_header X-Matched regex always;
        default_type application/json;
        return 200 "{}\n";
    }
}
```
Why: `location /api/` forwards API calls to the Flask app, the four `proxy_set_header` lines pass the visitor's details, and the timeouts stop Nginx waiting forever. The exact, prefix and regex locations return an `X-Matched` header so I can see the matching order.

**3. Test the config, reload and check the proxy**
```bash
docker exec nginx-practice nginx -t
docker exec nginx-practice nginx -s reload
curl http://shop.local:8092/api/products
curl http://shop.local:8092/api/health
```
Why: `nginx -t` first, then reload. The `curl` commands return the 5 products and the health answer, which proves the path browser, then Nginx, then Flask app, and back.

**4. See which location handled each URL**
```bash
curl -si http://shop.local:8092/api/ping | grep -iE "HTTP|X-Matched|pong"
curl -sI http://shop.local:8092/api/products | grep -i X-Matched
curl -sI http://shop.local:8092/api/data.json | grep -i X-Matched
```
Result: `exact`, `prefix` and `regex`. `/api/data.json` starts with `/api/`, but the regex location wins over a plain prefix.

**5. Make the app log the client IP**
```bash
cat >> docker/app/app.py <<'EOF'


# log the client IP that Nginx forwards (CI/CD task, Nginx block 2)
from flask import request as _request


@app.before_request
def _log_client_ip():
    print(
        "client real_ip=%s forwarded_for=%s remote_addr=%s path=%s"
        % (
            _request.headers.get("X-Real-IP", "-"),
            _request.headers.get("X-Forwarded-For", "-"),
            _request.remote_addr,
            _request.path,
        ),
        flush=True,
    )
EOF
cd docker && docker compose up -d --build app
```
Why: `@app.before_request` runs before every request, and `print(..., flush=True)` writes to the container log immediately. `--build app` rebuilds only the app image and does not touch the database volume.

**6. Check the real client IP in the app log**
```bash
curl -s http://shop.local:8092/api/products > /dev/null
curl -s -H "X-Forwarded-For: 203.0.113.5" http://shop.local:8092/api/products > /dev/null
cd docker && docker compose logs app --tail 6
```
Result: `client real_ip=172.17.0.1 forwarded_for=172.17.0.1 remote_addr=172.22.0.4 path=/api/products`, and for the fake header, `forwarded_for=203.0.113.5, 172.17.0.1`. `real_ip` is the visitor, `remote_addr` is the Nginx container, and Nginx appended the real address after the fake one. The visitor shows as a Docker address because Docker's networking sits between my terminal and Nginx.

**7. (Optional) See a 504**
```bash
cd docker && docker compose pause app
curl -i http://shop.local:8092/api/products
docker compose unpause app
```
Result: after about 10 seconds, `504 Gateway Time-out`. By contrast, `docker compose stop app` gives a fast 502, because the connection is refused.

---

# Block 3: Load balancing

## What I learned

**Reverse proxy vs load balancer.** A reverse proxy forwards requests to one server for me. A load balancer spreads requests across several servers, so no server is overloaded and one failure does not stop the site. Nginx does both with the same `proxy_pass`, pointed at a group of servers.

**`upstream` block.** A named group of servers, written at `http` level:
```nginx
upstream shoplite_app {
    server docker-app-1:5000;
    server docker-app-2:5000;
    server docker-app-3:5000;
}
```
Then `proxy_pass http://shoplite_app;` sends traffic to the group.

**Balancing methods.**
- Round robin (default): one request to each server in turn.
- `weight=3`: that server gets three times as many requests. Used when servers differ in power.
- `least_conn`: the next request goes to the server with the fewest active connections. Better when requests take very different times.
- `ip_hash`: the same client IP always goes to the same server. Used when a server keeps per-user state, such as sessions, that is not shared.

**Failure handling.** `max_fails=2` marks a server as unavailable after 2 failed attempts. `fail_timeout=10s` is the window in which failures are counted, and also how long the server stays out before Nginx tries it again. If a server fails, Nginx retries the same request on the next server, so the visitor does not see the failure. This is a passive health check: Nginx notices problems only when real requests fail. `backup` marks a server used only when the others are down, and `down` takes one out on purpose.

**`docker compose up --scale app=3`.** Starts three containers of the same service (`docker-app-1`, `-2`, `-3`) on the same networks. This works because the app has no fixed host port.

## Hands-on: 3 replicas, spread the requests, stop one

**1. Run 3 replicas**
```bash
git switch -c feature/nginx-lb
cd docker
docker compose up -d --scale app=3
docker compose ps
```
Why: three copies of the app give the load balancer something to balance. All three show as healthy.

**2. Write the upstream config and reload**
```nginx
upstream shoplite_app {
    server docker-app-1:5000 max_fails=2 fail_timeout=10s;
    server docker-app-2:5000 max_fails=2 fail_timeout=10s;
    server docker-app-3:5000 max_fails=2 fail_timeout=10s;
}

server {
    listen 80;
    server_name shop.local;
    root /usr/share/nginx/sites/shop;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://shoplite_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 10s;
    }
}
```
```bash
docker exec nginx-practice nginx -t && docker exec nginx-practice nginx -s reload
```
Why: the `upstream` lists the three replicas, and `proxy_pass http://shoplite_app` uses the group.

**3. Round robin: count requests per replica**
```bash
T=$(date -u +%Y-%m-%dT%H:%M:%SZ)
for i in $(seq 1 12); do curl -s -o /dev/null http://shop.local:8092/api/products; done
cd docker && docker compose logs --since "$T" app 2>/dev/null | grep "path=/api/products" | awk '{print $1}' | sort | uniq -c
```
Why: each app logs the requests it receives (from Block 2), and the first word of each log line is the container name. `T` is a start time, so only the new requests are counted. Result: 4, 4 and 4.

**4. Weights**
```bash
sed -i 's/docker-app-1:5000 max_fails=2/docker-app-1:5000 weight=3 max_fails=2/' cicd/nginx-practice/conf.d/default.conf
docker exec nginx-practice nginx -t && docker exec nginx-practice nginx -s reload
```
After 15 requests (same counting command): 9, 3 and 3, the 3:1:1 ratio.

**5. `ip_hash` and `least_conn`**
```bash
sed -i 's/weight=3 //' cicd/nginx-practice/conf.d/default.conf
sed -i 's/^upstream shoplite_app {/upstream shoplite_app {\n    ip_hash;/' cicd/nginx-practice/conf.d/default.conf
docker exec nginx-practice nginx -t && docker exec nginx-practice nginx -s reload
```
After 12 requests: all 12 went to one replica (`12 app-2`), because every request comes from the same client IP. For `least_conn`, I changed the line `ip_hash;` to `least_conn;` and reloaded. With quick requests the spread looks even, since the difference only shows when requests are slow. Then I removed the line to go back to round robin:
```bash
sed -i '/least_conn;/d' cicd/nginx-practice/conf.d/default.conf
docker exec nginx-practice nginx -t && docker exec nginx-practice nginx -s reload
```

**6. Stop one replica**
```bash
docker stop docker-app-2
for i in $(seq 1 12); do curl -s -o /dev/null -w "%{http_code} " http://shop.local:8092/api/products; done; echo
docker logs nginx-practice 2>&1 | grep -iE "upstream|failed|refused|unreachable|timed out" | tail -5
```
Result: twelve `200` responses, so every visitor got an answer. The error log shows `upstream timed out (110: Operation timed out) while connecting to upstream` for the stopped replica, then `upstream server temporarily disabled`. A stopped container's address on the Docker network does not answer, so Nginx waited for the 5-second connect timeout, marked the server as failed (`max_fails`), and used the other replicas.

**7. Bring it back**
```bash
docker start docker-app-2
docker exec nginx-practice nginx -s reload
```
Why: a restarted container can get a new IP, and Nginx resolved the names when it loaded the config, so a reload makes it look them up again. All three replicas serve traffic again (4, 4 and 4).

---

# Block 4: HTTPS

## What I learned

**TLS.** TLS (the S in HTTPS) encrypts the traffic between the browser and the server, so nobody on the way can read or change it, and it lets the browser check it is talking to the real site. The browser connects, the server sends its certificate (public key plus its name), the browser checks that it is valid, for that name and signed by an authority it trusts, and then they agree on a temporary shared key that encrypts everything.

**Certificates, keys and authorities.** The private key stays secret on the server, and the certificate is public. A certificate is the public key plus the name, signed by a Certificate Authority (CA) such as Let's Encrypt. Browsers trust a short list of CAs. A self-signed certificate is signed by itself, so the traffic is still encrypted, but browsers and `curl` warn that nobody trusted vouches for it. It is fine for learning and testing, but a real site should use a CA such as Let's Encrypt (free). A modern certificate lists its names in Subject Alternative Names (SAN), and browsers check the SAN.

**Nginx directives.**
```nginx
listen 443 ssl;
ssl_certificate     /etc/nginx/certs/shop.crt;
ssl_certificate_key /etc/nginx/certs/shop.key;
ssl_protocols TLSv1.2 TLSv1.3;
```
`listen 443 ssl` makes the port speak TLS, and `ssl_protocols` allows only modern versions (SSL and TLS 1.0 and 1.1 are insecure).

**HTTP to HTTPS redirect.** A server block on port 80 that only returns `301 https://$host$request_uri;`. 301 means moved permanently, and `$request_uri` keeps the path and query string.

**HSTS.** The header `Strict-Transport-Security: max-age=31536000` tells the browser to use only HTTPS for this site for a year, even if someone types `http://`. It stops downgrade attacks. I add it only when HTTPS works, because it is hard to undo.

## Hands-on: HTTPS with a self-signed certificate

**1. Generate the certificate and keep it out of Git**
```bash
git switch -c feature/nginx-https
mkdir -p cicd/nginx-practice/certs
openssl req -x509 -nodes -newkey rsa:2048 -days 365 \
  -keyout cicd/nginx-practice/certs/shop.key \
  -out cicd/nginx-practice/certs/shop.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,DNS:shop.local,IP:127.0.0.1"
printf '\n# TLS keys and certificates\ncicd/nginx-practice/certs/\ndocker/nginx/certs/\n*.key\n' >> .gitignore
git status --short
```
Why: `-x509` makes a self-signed certificate, `-nodes` leaves the key without a passphrase so Nginx can start without asking, `-newkey rsa:2048` creates a new 2048-bit key, `-days 365` is the validity, `-keyout` and `-out` are the two files, `-subj` sets the name, and `-addext "subjectAltName=..."` lists every name and IP the certificate is valid for. The `.gitignore` lines keep the private key out of Git, even in a private repo. `git status --short` shows only `.gitignore`, so the certs are not tracked.

**2. Write the HTTPS config**
```nginx
upstream shoplite_app {
    server docker-app-1:5000 max_fails=2 fail_timeout=10s;
    server docker-app-2:5000 max_fails=2 fail_timeout=10s;
    server docker-app-3:5000 max_fails=2 fail_timeout=10s;
}

# HTTP: redirect everything to HTTPS
server {
    listen 80;
    server_name localhost shop.local;
    return 301 https://$host:8443$request_uri;
}

# HTTPS: the ShopLite site
server {
    listen 443 ssl;
    server_name localhost shop.local;

    ssl_certificate     /etc/nginx/certs/shop.crt;
    ssl_certificate_key /etc/nginx/certs/shop.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000" always;

    root /usr/share/nginx/sites/shop;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://shoplite_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 10s;
    }
}
```
Why: the first block sends all HTTP to the HTTPS address with a 301. The `:8443` is in the redirect only because the practice container is published on 8443 (in the final stack on port 443 it is `https://$host$request_uri`). The second block serves the site over TLS, adds HSTS and still balances `/api/` across the three replicas.

**3. Recreate the container with the certs and port 443**
```bash
docker rm -f nginx-practice
docker run -d --name nginx-practice --restart unless-stopped -p 8092:80 -p 8443:443 \
  -v $PWD/cicd/nginx-practice/conf.d:/etc/nginx/conf.d:ro \
  -v $PWD/cicd/nginx-practice/sites:/usr/share/nginx/sites:ro \
  -v $PWD/cicd/nginx-practice/certs:/etc/nginx/certs:ro \
  nginx:alpine
docker network connect docker_frontend nginx-practice
docker restart nginx-practice
docker exec nginx-practice nginx -t
```
Why: a new `-p` and a new `-v` need a new container. `--restart unless-stopped` makes Docker start it again after a Docker or WSL restart. Recreating removes the network link, so I connect it again, and the restart lets Nginx resolve the replica names.

**4. Test HTTPS and the redirect**
```bash
curl -k https://localhost:8443/
curl -sI http://localhost:8092/ | grep -iE "HTTP|location"
curl -kL http://localhost:8092/api/products
curl -skI https://localhost:8443/ | grep -i strict-transport
curl https://localhost:8443/
```
Results:
- `curl -k https://localhost:8443/`: the shop page. `-k` means accept the self-signed certificate.
- The HTTP request: `301 Moved Permanently` with `Location: https://localhost:8443/`.
- `curl -kL`: follows the redirect and returns the 5 products.
- The HSTS header: `Strict-Transport-Security: max-age=31536000`.
- `curl` without `-k`: `SSL certificate problem: self-signed certificate`, because curl does not trust a certificate that no authority signed.

**5. Inspect the certificate**
```bash
openssl s_client -connect localhost:8443 -servername localhost </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
openssl s_client -connect localhost:8443 -servername localhost </dev/null 2>/dev/null | grep -E "Protocol|Cipher"
```
Result: `subject=CN = localhost` and `issuer=CN = localhost` (the same, which is what self-signed means), valid for 365 days, and `TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384`.

**6. Browser check.** Opening `https://localhost:8443` in Chrome shows "Your connection is not private" (`NET::ERR_CERT_AUTHORITY_INVALID`). After Advanced and Proceed, the shop page loads with a "Not secure" mark, as expected for a self-signed certificate.

---

# Block 5: Performance and security

## What I learned

**`gzip`.** Compresses text responses (HTML, CSS, JS, JSON) before sending, so pages load faster and use less bandwidth. The browser says it understands gzip (`Accept-Encoding: gzip`) and Nginx answers with `Content-Encoding: gzip`. `gzip_comp_level` sets the effort, `gzip_min_length` skips tiny files, and `gzip_types` lists the types to compress. Images and videos are not compressed, because they already are.

**Cache headers.** `expires 7d;` adds `Cache-Control: max-age=604800` and an `Expires` date, so the browser keeps static files (CSS, JS, images) for 7 days and does not ask again. HTML usually gets short or no caching.

**Custom error pages.** `error_page 502 503 504 /50x.html;` with `location = /50x.html { root ...; internal; }` shows a friendly page instead of Nginx's default. `internal` means the page can only be served as an error page, not opened directly.

**Rate limiting.** `limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;` (in `http`) tracks each client IP in 10 MB of memory and allows 5 requests per second. `limit_req zone=api_limit burst=5 nodelay;` (in a location) lets a spike of 5 extra requests through immediately, and beyond that Nginx answers an error. `limit_req_status 429;` makes that error 429 Too Many Requests (the default is 503).

**`client_max_body_size`.** The largest request body Nginx accepts (default 1 MB). A bigger one gets 413 Request Entity Too Large.

**`server_tokens off`.** Hides the Nginx version in the `Server` header and error pages, because attackers search for servers running versions with known bugs.

**Security headers.**
- `X-Content-Type-Options: nosniff`: the browser must not guess file types.
- `X-Frame-Options: SAMEORIGIN`: other sites cannot put my page in a frame (stops clickjacking).
- `Referrer-Policy: strict-origin-when-cross-origin`: limits what URL information is sent to other sites.
- `Strict-Transport-Security`: HSTS, from Block 4.
- `always` makes the header appear on error responses too.

One trap: `add_header` inside a `location` replaces the headers set at the `server` level instead of adding to them, so a location with its own `add_header` must repeat the security headers.

**Custom log format.** `log_format` with `$request_time` (`rt`, the total time) and `$upstream_response_time` (`urt`, the app's time) helps find slow requests. `urt=-` means the request never reached the app.

## Hands-on: gzip, caching, rate limiting and the other protections

**1. Create a test CSS file and an error page**
```bash
git switch -c feature/nginx-hardening
yes 'body { margin: 0; padding: 0; font-family: sans-serif; color: #333; }' | head -300 > cicd/nginx-practice/sites/shop/style.css
mkdir -p cicd/nginx-practice/sites/errors
cat > cicd/nginx-practice/sites/errors/50x.html <<'EOF'
<!doctype html>
<html><head><meta charset="utf-8"><title>ShopLite is busy</title></head>
<body style="font-family:sans-serif;text-align:center;margin-top:15%">
<h1>ShopLite is having a short break</h1>
<p>Please try again in a minute.</p>
</body></html>
EOF
```
Why: a 300-line CSS file (21,000 bytes) is big enough to see compression working, and the error page is what visitors see when the app is down.

**2. The hardened config**
```nginx
upstream shoplite_app {
    server docker-app-1:5000 max_fails=2 fail_timeout=10s;
    server docker-app-2:5000 max_fails=2 fail_timeout=10s;
    server docker-app-3:5000 max_fails=2 fail_timeout=10s;
}

limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

log_format shop_ext '$remote_addr [$time_local] "$request" $status $body_bytes_sent '
                    'rt=$request_time urt=$upstream_response_time ua="$http_user_agent"';

server {
    listen 80;
    server_name localhost shop.local;
    return 301 https://$host:8443$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost shop.local;

    ssl_certificate     /etc/nginx/certs/shop.crt;
    ssl_certificate_key /etc/nginx/certs/shop.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    server_tokens off;
    client_max_body_size 1m;
    limit_req_status 429;
    access_log /var/log/nginx/access.log shop_ext;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    gzip on;
    gzip_comp_level 5;
    gzip_min_length 256;
    gzip_vary on;
    gzip_types text/css application/javascript application/json text/plain image/svg+xml;

    root /usr/share/nginx/sites/shop;
    index index.html;

    error_page 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/sites/errors;
        internal;
    }

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg)$ {
        expires 7d;
    }

    location /api/ {
        limit_req zone=api_limit burst=5 nodelay;
        proxy_pass http://shoplite_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 10s;
    }
}
```
```bash
docker exec nginx-practice nginx -t && docker exec nginx-practice nginx -s reload
```

**3. Prove gzip works**
```bash
curl -sk -H "Accept-Encoding: gzip" -I https://localhost:8443/style.css | grep -i content-encoding
curl -sk https://localhost:8443/style.css | wc -c
curl -sk -H "Accept-Encoding: gzip" https://localhost:8443/style.css | wc -c
```
Result: `Content-Encoding: gzip`, 21,000 bytes without compression and only 175 bytes with it.

**4. Prove the cache headers**
```bash
curl -skI https://localhost:8443/style.css | grep -iE "cache-control|expires"
curl -skI https://localhost:8443/ | grep -iE "cache-control|expires" || echo "no cache headers on html"
```
Result: the CSS has `Cache-Control: max-age=604800` (7 days) and an `Expires` date, and the HTML page has none.

**5. Prove rate limiting**
```bash
for i in $(seq 1 20); do curl -sk -o /dev/null -w "%{http_code} " https://localhost:8443/api/health; done; echo
sleep 2
curl -sk -o /dev/null -w "%{http_code}\n" https://localhost:8443/api/health
```
Result: `200 200 200 200 200 200 429 429 429 ...`. The first request plus the burst of 5 pass, then Nginx answers 429. Because the limit refills at 5 per second, one more `200` can slip in later in the run. After the 2-second wait, a single request returns `200`. The error log shows `limiting requests, excess: ... by zone "api_limit"`.

**6. Prove the other protections**
```bash
curl -skI https://localhost:8443/ | grep -iE "^server|x-content-type|x-frame|referrer|strict-transport"
head -c 2000000 /dev/zero | tr '\0' 'a' > /tmp/big.txt
curl -sk -o /dev/null -w "%{http_code}\n" -X POST --data-binary @/tmp/big.txt https://localhost:8443/api/products
docker logs --tail 3 nginx-practice
```
Result: `Server: nginx` with no version number, the four security headers, `413` for the 2 MB upload (over the 1 MB limit; the log says `client intended to send too large body: 2000000 bytes`), and log lines with `rt=` and `urt=` (`urt=-` for the rejected upload, because it never reached the app).

**7. Prove the custom error page**
```bash
cd docker && docker compose stop app && cd ..
curl -ski https://localhost:8443/api/products | head -20
cd docker && docker compose start app && cd ..
docker exec nginx-practice nginx -s reload
```
Result: with all replicas stopped, the response is `504 Gateway Time-out` (Nginx tried all three replicas, 5 seconds each, so `rt=16.407 urt=5.005, 5.006, 5.006`) and the body is the "ShopLite is having a short break" page instead of the default Nginx error. The security headers are still present because of `always`. After starting the app and reloading, the 5 products return.

---

# Nginx practice checklist

| Item | What I did |
|---|---|
| `nginx -t` before every reload, and what it checks | Ran `docker exec nginx-practice nginx -t` before every reload. It checks the syntax, that included files exist, and that the certificate files can be opened, and it refuses a bad config without touching the running server. |
| `nginx -T` to print the full loaded config | `docker exec nginx-practice nginx -T | head -40` showed the main config and `include /etc/nginx/conf.d/*.conf;`. |
| Which `location` handles a request and why | `/style.css` uses the regex location (cache headers), `/api/health` uses `location /api/` (proxied to the app), `/` uses `location /`. Order: exact, then longest prefix (a `^~` prefix stops there), then regexes in file order, then the longest prefix. |
| `curl -I` and read every header | `curl -skI https://localhost:8443/` showed `Server: nginx` (no version), HSTS, `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy`. |
| `curl -k https://localhost` and `openssl s_client` | Done in Block 4 (steps 4 and 5). |
| `tail -f` the logs while sending requests | `(docker logs -f --tail 0 nginx-practice &)`, then two `curl`s: `GET /api/products ... 200 ... rt=0.032 urt=0.033` and `GET /nothing ... 404 ... urt=-` (Nginx answered itself). `--tail 0` shows only new lines. |
| Break the config on purpose, read the error, fix it | Added `bad_directive on;`, and `nginx -t` said `unknown directive "bad_directive" in /etc/nginx/conf.d/default.conf:27` and `test failed`. I did not reload. I restored the backup and `nginx -t` passed again. |

---

# Quiz answers: Nginx

1. **What is the difference between a reverse proxy and a load balancer? Can Nginx be both?**
   A reverse proxy forwards client requests to a backend server on the client's behalf. A load balancer spreads requests across several backend servers. Yes, Nginx does both: `proxy_pass` pointed at an `upstream` group is a reverse proxy and a load balancer at the same time.

2. **Why do you set `X-Forwarded-For` and `X-Real-IP`?**
   Behind a proxy the app only sees Nginx's IP. These headers carry the real visitor IP, so the app can log it, rate-limit by it or block it. I showed this by logging them in the Flask app.

3. **When would you use `least_conn` instead of round robin?**
   When requests take very different times (uploads, slow reports), so some servers stay busy longer. `least_conn` sends the next request to the server with the fewest active connections, while round robin just takes turns.

4. **What happens if you reload Nginx with a broken config?**
   The reload is refused and the old config keeps serving, so there is no downtime. A restart with a broken config can leave Nginx down. That is why I run `nginx -t` first.

5. **Why is a self-signed certificate fine for learning but not for a real site?**
   The traffic is still encrypted, but no trusted authority vouches for the certificate, so browsers show a security warning and visitors cannot tell my site from an impostor. A real site uses a CA such as Let's Encrypt (free), which browsers already trust.

---

# Screenshots to keep (in `cicd/screenshots/`)

- Round robin counts (4, 4, 4), weights (9, 3, 3) and `ip_hash` (all on one replica).
- Twelve `200`s while `docker-app-2` was stopped, and the error log lines.
- The browser warning for the self-signed certificate, and the shop page after Proceed.
- The `301` redirect and the certificate details from `openssl s_client`.
- Rate limiting: `200`s then `429`s.
- The custom 50x page with the app stopped.
- `nginx -t` failing on `bad_directive`.
