[How to install redis extension for php 7](https://stackoverflow.com/questions/46955555/how-to-install-redis-extension-for-php-7)

# 安裝 php redis extension
```

RUN pecl install redis && docker-php-ext-enable redis


sudo service php7.0-fpm restart

(optional: run php -m for listing the php modules).

Now, you can use the Redis class in your php code.

```

# 查詢 larvel 套件
```
[php artisan] (https://laravel.tw/docs/4.2/quick)

專案下的 composer.json，會記錄安裝的套件

```