* [Битрикс случайная статья и ajax обновление](http://forwww.com/bitrix-random-article/)
* [Применение технологии AJAX в компоненте Битрикс](https://blog.sokov.org/primenenie-texnologiya-ajax-v-komponente-bitriks/comment-page-1/)
* [Правильный AJAX в 1С-Битрикс](https://verstaem.com/ajax/ajax-1c-bitrix/)
* [Простой ajax на jQuery](http://www.khtulhu.org.ua/veb-programmirovanie/591-prostoj-ajax-na-jquery.html)

Подключает служебную часть пролога в битриксе. При этом шаблон сайта не подключается. С помощью этой строки мы получаем доступ к АПИ битрикса и при этом никакого лишнего html кода не выводится.
```php
<?require_once($_SERVER['DOCUMENT_ROOT']. "/bitrix/modules/main/include/prolog_before.php");
```
Загрузка в ноду. Передача методом GET
```php
var _obj = document.querySelector('.indicator span');
BX.ajax.insertToNode( '/handlers/testajax.php', _obj);
```