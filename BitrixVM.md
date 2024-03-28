### Запускаем Битрикс24 локально

* Установить гипервизор
* VMWare
* VirtualBox
* HyperV
* OVA

Скачать и запустить соответствующий  образ BitrixVM ```https://www.1c-bitrix.ru/download/intranet.php```


### Установка на CentOS 7

* Скачиваем BitrixEnv: ```wget https://repo.bitrix.info/yum/bitrix-env.sh```
* Ставим права на выполнение ```chmod +x bitrix-env.sh```
* Запускаем установщик ```./bitrix-env.sh```
* Следуем инструкциям ```/root/menu.sh/```

[Подробно в документации](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=37&LESSON_ID=8811&LESSON_PATH=3908.8809.8811)

### Установка только BitrixVM.CRM

```
wget http://repo.bitrix.info/yum/bitrix-env-crm.sh && chmod +x bitrix-env-crm.sh && ./bitrix-env-crm.sh
```

[VMBitrix.CRM](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=37&LESSON_ID=11681&LESSON_PATH=3908.8809.11681)


### Меню BitrixVM (menu.sh)

```
1. Manage servers in the pool  (Управление серверами пула)
2. Configure localhost settings  (Управление локальным сервером)
3. Configure MySQL service for the pool  (Настройка службы MySQL для пула)
4.Configure Memcached service for the pool (Настройка службы Memcached для пула)
5. Configure pool monitoring (Мониторинг)
6. Configure pool sites  (Управление сайтами)
7. Configure Sphinx service for the pool  (Управление Sphinx)
8. Manage pool web servers  (Управление веб-серверами)
9. Configure Push/RTC service for the pool  (Настроить сервис Push/RTC)
10. Background pool tasks  (Фоновые задачи)
11. Configure Transformer service  (Настроить сервис «Конвертер файлов»)
```

### Файловая структура


* ```root``` - домашняя директория root
* ```/home/bitrix/www``` - тут лежат все файлы вашего проекта
* ```/home/bitrix/ext_www/домен``` - при многосайтовости сюда добавляются дополнительные сайты и порталы
* ```/var/log/httpd/```, ```/var/log/nginx/``` - логи сервера. Можно посмотреть ошибки
* ```/etc/php.d``` - папка с модулями PHP, по умолчанию многие нужные отключены (curl, phar, xmlreader)


### Увеличение дискового пространства BitrixVM

* добавить в виртуальную машину еще один жесткий диск, смонтировать его в системе и перенести на него часть контента
* увеличить размер существующего виртуального жесткого диска

```fdisk``` - утилита для управления разделами на жестком диске

```resize2fs``` - утилита для изменения размеров файловой системы разделов

Подробно в документации: ```https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=37&CHAPTER_ID=08883``` 