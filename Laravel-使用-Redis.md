https://vocus.cc/article/625ba2bdfd89780001a72207

# Laravel 使用 Redis

如何在laravel中使用redis，在laravel中有phpredis與predis兩種可以選擇，
phpredis是用C寫的PHP擴充套件，
predis是用PHP寫的，其實兩者速度上沒有差很多，還是要依專案需求來選擇。
對於使用Laravel來講，可以直接用composer來安裝predis，可以說是相當方便:
```
$ composer require predis/predis

```