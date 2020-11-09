https://mrcappuccino.ru/blog/post/work-with-basket-bitrix-d7


## Deprecated

### GetList
```result_modifier.php``` в компоненте ```catalog.section```
```php
<? if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true) die();

$arBasketItems = array();

$dbBasketItems = CSaleBasket::GetList(
    array(
        "ID" => "ASC"
    ),
    array(
        "FUSER_ID" => CSaleBasket::GetBasketUserID(),
        "LID" => SITE_ID,
        "ORDER_ID" => "NULL"
    ),
    false,
    false,
    array("ID",
          "PRODUCT_ID",
          "QUANTITY",
          "DELAY",
          "CAN_BUY",
          "PRICE")
);


// Получаем актуальную корзину пользователя
while ($arItems = $dbBasketItems->Fetch())
{
    $arBasketItems[] = $arItems['PRODUCT_ID'];
}

//Если товар есть в корзине, то устанавливаем флаг
foreach($arResult['ITEMS'] as &$arItem){

    if (in_array($arItem['ID'], $arBasketItems)) {
        $arItem['INBASKET'] = 'Y';
    }
}
```
Для торговых предложений

```php
<? if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true) die(); ?>
<?php

$arBasketItems = array();

$dbBasketItems = CSaleBasket::GetList(
    array(
        "ID" => "ASC"
    ),
    array(
        "FUSER_ID" => CSaleBasket::GetBasketUserID(),
        "LID" => SITE_ID,
        "ORDER_ID" => "NULL"
    ),
    false,
    false,
    array("ID",
          "PRODUCT_ID",
          "QUANTITY",
          "DELAY",
          "CAN_BUY",
          "PRICE")
);


// Получаем актуальную корзину пользователя
while ($arItems = $dbBasketItems->Fetch())
{
    $arBasketItems[] = $arItems['PRODUCT_ID'];
}


$arIDsBasketItems = [];
// получить по ID торгового предложения ID товара
foreach($arBasketItems as $arItemB){

    $arIDsBasketItems[] = CCatalogSku::GetProductInfo($arItemB);
}
//Собираем массив для удобства
foreach($arIDsBasketItems as $arItem){
    $arNew[] = $arItem['ID'];
}

//Если товар есть в корзине, то устанавливаем флаг
foreach($arResult['ITEMS'] as &$arItem){

    if (in_array($arItem['ID'], $arNew)) {
        $arItem['INBASKET'] = 'Y';
    }

}
?>
```

D7 https://blog.budagov.ru/dobavlenie-v-korzinu-na-d7/#cut  