Необходимо  
1. На странице ```detail.php``` разместить компонент детальной карточки товара ```Контент-каталог-элемент каталога детально``` 
2. передать необходимые параметры. 
```
...
Код элемента: ={$_REQUEST["ELEMENT_CODE"]}
Код раздела: ={$_REQUEST["SECTION_CODE"]}
Тип цены: BASE
```
3. Скопировать с сервера ```/catalog_tech/detail.php``` на локалку

4. Скопировать шаблон в шаблон сайта. 
```php
<?$APPLICATION->IncludeComponent("bitrix:catalog.element", 
    "skillbox_element", 
    Array(
```