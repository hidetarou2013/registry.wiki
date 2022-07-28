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


![private3](https://user-images.githubusercontent.com/4464219/181506106-226cfab6-652e-416a-98e0-e5e82a56a9cf.png)


http://private3.registry.local:9080/