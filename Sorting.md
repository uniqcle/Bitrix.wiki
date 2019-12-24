**Логика:** При смене события на "select" идет редирект на страницу с учетом сортировки. 

В вызове компонента ```catalog.section``` на странице ```index.php```
```php
...
"ELEMENT_SORT_FIELD" => "sort",
"ELEMENT_SORT_FIELD2" => "id",
"ELEMENT_SORT_ORDER" => "asc",
"ELEMENT_SORT_ORDER2" => "desc",
...
```