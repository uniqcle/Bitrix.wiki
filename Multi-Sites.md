- создать поддомен в панели хостинга
- перенести файлы (установить), 
- пробросил симлинки на общие папки bitrix и upload
```
ln -s /var/www/sibagrot/data/www/sibagrotrade.com/bitrix /var/www/sibagrot/data/www/kras.sibagrotrade.com
ln -s /var/www/sibagrot/data/www/sibagrotrade.com/upload /var/www/sibagrot/data/www/kras.sibagrotrade.com
```
Создать в админке 3-й сайт и привязать шаблон. 

> Проверить пользователем sibagrot. Также добавили настройки "реврайтов" в конфигурацию вебсервера (так как сайт работает в режиме FastCGI (Nginx + PHP-FPM)) для корректной работы ЧПУ.

В Настройки->Настройки модулей->Интернет магазин включить ```Указать сайты, которые являются магазинами```