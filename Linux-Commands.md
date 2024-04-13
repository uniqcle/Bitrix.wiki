```
yum install установка пакетов
top - диспетчер задач 
du - посмотреть сколько места занимает та или иная папка
```

```
systemctl restart httpd - перезагрузить apache
service mysql restart - перезагрузить mysql
service network restart
```

```
nginx -t
systemctl status nginx
systemctl restart nginx
systemctl start nginx    // запуск
systemctl enable nginx
```

```
grep -iRI "поисковая фраза" /home/bitrix/www/ - поиск строки в файлах

> Archive
tar -cvf archive.tar.gz /path/to/files - запаковать файл в архив
tar -xvf archive.tar.gz - распаковать файл из архива
```



> ```aptitude``` 

```
apt-get install aptitude 
aptitude update
aptitude install <package>
aptitude remove <package>
aptitude search php | grep 8
```

### ```PHP``` 

```
aptitude install 
php8.2 
php8.2-curl
php8.2-mysql
php8.2-fpm
```

Файлы конфигигураций php - apache2
/etc/php/8.2/apache2/conf.d
/etc/php/8.2/cli/conf.d      # если запускаем php через консоль

Подключение доп. модулей
aptitude install php8.2-curl  # устанавливаем модуль
/usr/sbin/phpenmod curl       # включаем модуль
/usr/sbin/phpdismod curl      # выключаем модуль

php8.2-imagick
php8.2-mysql
php-mysqli
php-mysqlnd
php8.2-pdo-mysql
php8.2-soap
php8.2-zip
php8.2-memcached
php8.2-xdebug 

/etc/init.d/apache2 restart   # systemctl restart apache2
```

### ```Apache2```

```
aptitude install apache2 libapache2-mod-php8.2
/var/www/html/index.html

# меняем права при необходимости
ls -la
chmod 777 *

# настройки etc/apache2
# 1. шаг правим DocumentRoot /home/projects в 000-default.conf
etc/apache2/sites-available/ 


# 2. шаг Добавляем директиву в apache2.conf
 <Directory /home/projects>
 	Options Indexes FollowSymLinks
 	AllowOverride None
 	Require all granted
 </Directory>

# 3. шаг Перезагрузка
/etc/init.d/apache2 restart   # systemctl restart apache2

# редирект запросов на index.php (если отсутствует файл/папка)

```

