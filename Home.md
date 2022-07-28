Welcome to the registry wiki!

# memo

## openssl

```
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout domain.key -out domain.crt
```

```
docker run --rm --entrypoint htpasswd registry:v2 -Bbn dockman qwerty > tmp/nginx.htpasswd
docker run --rm --entrypoint htpasswd registry:2 -Bbn dockman qwerty > tmp/nginx.htpasswd

docker run --entrypoint htpasswd registry:2 -Bbn dockman qwerty > tmp/htpasswd
```

```
docker login -u=dockman private3.registry.local:5043
```