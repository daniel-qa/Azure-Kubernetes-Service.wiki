[How to install redis extension for php 7](https://stackoverflow.com/questions/46955555/how-to-install-redis-extension-for-php-7)

# 安裝 php redis extension
```
sudo pecl install redis
sudo service php7.0-fpm restart
(optional: run php -m for listing the php modules).

Now, you can use the Redis class in your php code.

```