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