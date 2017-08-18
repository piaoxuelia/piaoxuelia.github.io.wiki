打开官网
https://laravel.com/docs/5.4

找到安装语句，在命令行执行
composer create-project --prefer-dist laravel/laravel laravel

安装器
composer global require "laravel/installer"

并不能单独执行laravel命令，需要加入环境变量
sudo vi /etc/profile

path加入 :.config/composer/vendor/bin/

执行 source /etc/profile

然后就可以单独使用laravel命令了

laravel new test新建test项目