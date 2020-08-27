https://forwww.com/bitrix-set-price-init-php/#comment-8191
https://forwww.com/bitrix-optimal-price/

## 

<details> 
<summary>  Получение цены для отдельной группы пользователей  </summary> 

```php
// Для группы пользователей "Оптовики" заведен отдельный тип цен, 
// поэтому вы можете получить цену например так:
\Bitrix\Main\Loader::includeModule('catalog');

$price = \Bitrix\Catalog\PriceTable::query()
    ->setSelect(['*'])
    ->setFilter([
        '=PRODUCT_ID' => 123456,
        '=CATALOG_GROUP_ID' => $rsGr,
    ])
    ->exec()
    ->fetch();

print_r($price);
```
где в ```CATALOG_GROUP_ID``` передавайте предварительно вычисленный для текущей группы пользователя тип цен.

Например, так
```php
if( CSite::InGroup (array( OPT_GROUP_USERS ) ) ){
	$rsGr = OPT_PRICE_TYPE_BEFORE_SALE;
} elseif( CSite::InGroup (array( KRUPNOPT_GROUP_USERS ) ) ){
	$rsGr = KRUPN_OPT_PRICE_TYPE_BEFORE_SALE;
} else {
	$rsGr = OPT_PRICE_TYPE_BEFORE_SALE;
}
```
</details> 

### ```CPrice::Add()```
```php
                // добавляем цены нашему товару
                // собираем массив
                $arFields = Array(
                    "CURRENCY"         => "RUB",       // валюта
                    "PRICE"            => $price,      // значение цены
                    "CATALOG_GROUP_ID" => 1,           // ID типа цены
                    "PRODUCT_ID"       => $elemOfferID,  // ID товара (элемента инфоблока)
                );
                // добавляем цену
                CPrice::Add( $arFields );
```