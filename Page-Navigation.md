Компонент ```/bitrix/components/bitrix/system.pagenavigation/``` 

### Шаги 

* Добавляем компонент на тестовую страницу
* Копируем компонент в свой шаблон
* Далее подключаем его к ```catalog.section```
* Модифицируем


**Добавляем компонент**

Копируем в ```/bitrix/components/bitrix/``` на локалку

- В PhpStorm ```Remove Path From Excluded``` на папке ```bitrix```
- На папке ```system.pagenavigation``` нажимаем ```Download from here``` (загружаем только этот компонент)
- На папке ```bitrix``` нажимаем ```Exclude Path``` (обратно исключаем папки от отслеживание)

**Копируем в свой шаблон**
- Создаем папку ```system.pagenavigation``` в ```local/templates/skillbox/components/bitrix/```
- Копируем шаблон ```.default```
- Удаляем ```/bitrix/components/bitrix/system.pagenavigation``` на локалке

**Подключаем его к ```catalog.section```**
- Называем шаблон. Например, ```skillbox```
- В параметрах ```catalog.section``` подключаем
```php
...
"PAGER_TEMPLATE" => "skillbox",	// Шаблон постраничной навигации
...
```

**Модифицируем**
- Выводим ```arResult``` в шаблоне ```catalog.section```
- Все что содержит ```NAV``` может понадобиться, в частности ```$arResult['NAV_STRING']``` содержит html-код
- В параметрах ```catalog.section```
```php
...
"PAGE_ELEMENT_COUNT" => "18",	// Количество элементов на странице
...
```
- Переносим верстку в шаблон ```system.pagenavigation```

```php
[NavRecordCount] => 12  // Общее кол-во записей
[NavPageCount] => 6     // Кол-во страниц
[NavPageNomer] => 1     // Номер активной страницы
```


### AdditionallLinks
* [Механизм "Показать еще" в Битрикс ](https://ydmitry.ru/blog/mekhanizm-pokazat-eshche-v-bitriks/)
* [ Ajax подгрузка контента при прокрутке страницы Битрикс ](https://nikolaus.by/blog/programmirovanie/ajax-podgruzka-kontenta-pri-prokrutke-stranitsy-bitriks/)
* [Постраничная навигация](http://www.khtulhu.org.ua/veb-programmirovanie/265-bitriks-getlist-i-postranichnaya-navigatsiya.html)