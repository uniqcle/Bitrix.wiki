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