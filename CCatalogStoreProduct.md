### ```CCatalogStoreProduct::Add()```
```php
//Теперь добавим количество по складам. Пример для склада с ID 1:
$arFields = Array(
   "PRODUCT_ID" => $ID,
   "STORE_ID"   => $storeID,
   "AMOUNT"     => $rest,
);
CCatalogStoreProduct::Add($arFields);
```