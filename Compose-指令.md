https://www.runoob.com/w3cnote/composer-install-and-usage.html

## 更新所有依赖
$ composer update

## 遇到问题？

1. 建议先将Composer版本升级到最新：

composer self-update

2. 执行诊断命令：

composer diagnose

3. 清除缓存：

composer clear

4. 若项目之前已通过其他源安装，则需要更新 composer.lock 文件，执行命令：

composer update --lock