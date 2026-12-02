![Docker Image CI](https://github.com/pokyunn/php/workflows/Docker%20Image%20CI/badge.svg)


## Generate and push image

```
docker login
docker build -t [username]/php:[tag-name] [path]
docker push [username]/php:[tag-name]

ex:

docker build -t pokyunn/php:8.5-fpm-alpine ./8.5/alpine/fpm --no-cache
docker push pokyunn/php:8.5-fpm-alpine
```

## Runtime settings (8.4+)

php.ini values that can be changed with env vars, no rebuild needed:

| Env var | Default |
|---|---|
| `PHP_DATE_TIMEZONE` | `UTC` |
| `PHP_MEMORY_LIMIT` | `1G` |
| `PHP_MAX_EXECUTION_TIME` | `120` |
| `PHP_UPLOAD_MAX_FILE_SIZE` | `50M` |
| `PHP_POST_MAX_SIZE` | `50M` |

```
docker container run --rm -e PHP_MEMORY_LIMIT=512M pokyunn/php:8.6-fpm-alpine php -i | grep memory_limit
```

## Cleanup local

```
docker container prune -f
docker image prune -af
```

### Cleanup everything
`docker system prune -af`


### Test
```
docker container run --rm -v $(pwd):/app/ pokyunn/php:8.5-fpm-alpine php /app/test.php
docker container run --rm -v $(pwd):/app/ pokyunn/php:8.5-fpm-alpine php -v
```
