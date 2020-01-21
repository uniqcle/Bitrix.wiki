Компонент ```/bitrix/components/bitrix/system.pagenavigation/``` 

**Шаги**

* Добавляем компонент на тестовую страницу
* Копируем компонент в свой шаблон
* Модифицируем
* Далее подключаем его к ```catalog.section```

**Добавляем компонент**

Копируем в ```/bitrix/components/bitrix/``` на локалку

- В PhpStorm ```Remove Path From Excluded``` на папке ```bitrix```
- На папке ```system.pagenavigation``` нажимаем ```Download from here``` (загружаем только этот компонент)
- На папке ```bitrix``` нажимаем ```Exclude Path``` (обратно исключаем папки от отслеживание)

**Копируем в свой шаблон**
- Создаем папку ```system.pagenavigation``` в ```local/templates/skillbox/components/bitrix/```
- Копируем шаблон ```.default```
- Удаляем ```/bitrix/components/bitrix/system.pagenavigation``` на локалке



### AdditionallLinks
* [Механизм "Показать еще" в Битрикс ](https://ydmitry.ru/blog/mekhanizm-pokazat-eshche-v-bitriks/)
* [ Ajax подгрузка контента при прокрутке страницы Битрикс ](https://nikolaus.by/blog/programmirovanie/ajax-podgruzka-kontenta-pri-prokrutke-stranitsy-bitriks/)
* [Постраничная навигация](http://www.khtulhu.org.ua/veb-programmirovanie/265-bitriks-getlist-i-postranichnaya-navigatsiya.html)