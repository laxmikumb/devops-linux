# CI/CD and Nginx notes

Every command and config change is logged here with one line on what it does.

## Nginx Block 1: how Nginx works
- `docker run -d --name nginx-practice -p 8092:80 -v ...conf.d:/etc/nginx/conf.d:ro -v ...sites:/usr/share/nginx/sites:ro nginx:alpine`: runs Nginx in Docker with my config and two sites mounted read-only.
- Two `server` blocks on port 80 with `server_name shop.local` and `server_name admin.local`: Nginx chooses the site by the Host header.
- `echo "127.0.0.1 shop.local admin.local" >> /etc/hosts`: points both names to my machine.
- `nginx -t`: checks the config before use; it printed "syntax is ok" and "test is successful".
- `curl http://shop.local:8092` and `curl http://admin.local:8092`: showed two different pages from one Nginx on the same port.

## Nginx Block 2: reverse proxy
- `docker network connect docker_frontend nginx-practice`: puts my practice Nginx on the ShopLite network so it can reach the app by the name `app`.
- `location /api/ { proxy_pass http://app:5000; ... }`: forwards `/api/` requests to the Flask app, URL unchanged (no trailing slash on proxy_pass).
- `proxy_set_header Host $host; X-Real-IP $remote_addr; X-Forwarded-For $proxy_add_x_forwarded_for; X-Forwarded-Proto $scheme`: passes the visitor's host, IP and protocol to the app.
- `proxy_connect_timeout 5s; proxy_send_timeout 10s; proxy_read_timeout 10s`: stops Nginx waiting forever on a stuck app (502 when refused, 504 on timeout).
- `location = /api/ping` (exact), `location /api/` (prefix), `location ~ \.json$` (regex): the X-Matched header showed exact, prefix and regex; regex beat the prefix for `/api/data.json`.
- Added `@app.before_request` in app.py that prints X-Real-IP, X-Forwarded-For and remote_addr; `docker compose up -d --build app` rebuilt the app; `docker compose logs app` shows the client IP.
- `curl -H "X-Forwarded-For: 203.0.113.5"`: the app logged the fake address first and the real one appended.
