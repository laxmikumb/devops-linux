# CI/CD and Nginx notes

Every command and config change is logged here with one line on what it does.

## Nginx Block 1: how Nginx works
- `docker run -d --name nginx-practice -p 8092:80 -v ...conf.d:/etc/nginx/conf.d:ro -v ...sites:/usr/share/nginx/sites:ro nginx:alpine`: runs Nginx in Docker with my config and two sites mounted read-only.
- Two `server` blocks on port 80 with `server_name shop.local` and `server_name admin.local`: Nginx chooses the site by the Host header.
- `echo "127.0.0.1 shop.local admin.local" >> /etc/hosts`: points both names to my machine.
- `nginx -t`: checks the config before use; it printed "syntax is ok" and "test is successful".
- `curl http://shop.local:8092` and `curl http://admin.local:8092`: showed two different pages from one Nginx on the same port.
