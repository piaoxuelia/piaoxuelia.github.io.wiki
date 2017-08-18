php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"

 sudo mv composer.phar /usr/local/bin/composer
 composer -V

直接使用发现composer 并不能找到此命令

cd /usr/local/bin/
ll
原因：/usr/local/bin/下的composer文件夹权限不够

sudo chmod 755 composer

然后全局使用composer命令就可以了

composer config -gl
查看配置

composer中文站 https://pkg.phpcomposer.com
使用国内镜像，更改镜像地址：
修改全局配置：


composer config -g repo.packagist composer https://packagist.phpcomposer.com








修改单独配置
1.先在自己的项目下新建composer.json文件
vi  composer.json
此文件时json对象，所以在文件中输入 {} 保存，退出
执行如下命令


composer config repo.packagist composer https://packagist.phpcomposer.com








重新打开 composer.json，会自动添加进内容：

"repositories": {
    "packagist": {
        "type": "composer",
        "url": "https://packagist.phpcomposer.com"
    }
}

可以使用composer进行安装了
如安装monolog
1.composer search monolog
2.composer show --all  monolog/monolog
3.在composer.json中加入依赖关系
 "require": {"monolog/monolog":"1.2.*"}

4.  composer install

使用命令行安装
composer require symfony/http-foundation
会直接将安装好的依赖加入到composer.json文件中

安装好的依赖都在vendor文件夹中

删除依赖：
1. composer.json文件中相应的依赖语句去掉
在命令行执行
2.composer update