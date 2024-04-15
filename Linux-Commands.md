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


```
systemctl start nginx Запуск 
systemctl stop nginx Отключение 
systemctl restart nginx Перезапуск 
systemctl reload nginx Перезагрузка 

systemctl enable nginx добавим программу в автозагрузку
systemctl is-enabled nginx проверим его наличие в автозагрузке
systemctl status nginx Проверка состояния службы 
sudo nginx -t Тестирование конфигурации 

service nginx status Проверим статус работы веб-сервера
service php7.4-fpm restart Перезагружаем сервис php-fpm, чтобы он мог перечитать файлы конфигураций
service php7.4-fpm status 
```

```
server
        {
        listen 80;
    	  server_name sampledomain.ru www.sampledomain.ru;
          charset utf-8;
          root /home/sampledomain.ru;
          index index.php index.html index.htm;

    # Static content
        	location ~* ^.+.(jpg|jpeg|gif|png|css|zip|tgz|gz|rar|bz2|doc|xls|exe|pdf|ppt|txt|tar|mid|midi|wav|mp3|bmp|flv|rtf|js|swf|iso)$ {
          root /home/sampledomain.ru;
                   }

        location ~ \.php$
          {
            include fastcgi.conf;
            fastcgi_intercept_errors on;
            try_files $uri =404;
            fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
          }

      location / {
          try_files $uri $uri/ /index.php?q=$uri$args;
      }
    }
```