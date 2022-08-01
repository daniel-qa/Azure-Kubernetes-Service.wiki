* 在yml中在每个需要换行的末尾 加上一个  \  同时要注意，把整个用双引号括起来

```
"hello \
 world"
```

```
RUN echo "upstream php-upstream { server ${PHP_UPSTREAM_CONTAINER}:${PHP_UPSTREAM_PORT}; }" > /etc/nginx/conf.d/upstream.conf \
    && rm /etc/nginx/conf.d/default.conf
```