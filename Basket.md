```\Bitrix\Sale\Basket``` - класс для работы с корзиной.

* [Корзина (```Sale\Basket```)](https://github.com/uniqcle/Bitrix/wiki/Basket#salebasket) 
* [Товар в корзине (```Sale\BasketItem```)](https://github.com/uniqcle/Bitrix/wiki/Basket#salebasketitem)
* [Свойства товаров в корзине (```Sale\BasketPropertiesCollection```)](https://github.com/uniqcle/Bitrix/wiki/Basket#salebasketpropertiescollection)
* [ORM Classes](https://github.com/uniqcle/Bitrix/wiki/Basket#orm-classes)
* [Events](https://github.com/uniqcle/Bitrix/wiki/Basket#events)
* [Deprecated](https://github.com/uniqcle/Bitrix/wiki/Basket#deprecated)
* [Additional](https://github.com/uniqcle/Bitrix/wiki/Basket#additional)

### ```Sale\Basket```

> Получить корзину текущего юзера

```php
$basket = \Bitrix\Sale\Basket::loadItemsForFUser(
             \Bitrix\Sale\Fuser::getId(),
             \Bitrix\Main\Context::getCurrent()->getSite() // Примечание: getSite работает только в публичной части.
          );
// Информация о корзине
$price = $basket->getPrice();           // Цена с учетом скидок
$fullPrice = $basket->getBasePrice();  // Цена без учета скидок
$weight = $basket->getWeight();        // Общий вес корзины
$orderBasket = $basket->getOrderableItems(); // Получение товаров в корзине, доступных для покупки (```CAN_BUY=Y```)

// Или получить корзину заказа
$basket = Sale\Order::load($orderId)->getBasket();  // $orderId номер заказа
// или
$basket = Sale\Basket::loadItemsForOrder($order); // $order объект заказа

// Корзина в виде, пригодной для использования в письме или для вывода количества товаров
var_dump($basket->getListOfFormatText()); // возвращает корзину в читаемом виде:
// array(2) { [11]=> string(101) "Тарелка [Цвет: Кофе с молоком] - 2 : 2 199 руб." [12]=> string(65) "Кружка - 1 : 1 899 руб." }
var_dump($basket->getQuantityList()); // возвращает массив "количеств" товаров в корзине:
// array(3) { [11]=> float(2) [12]=> float(1) }

var_dump(array_sum($basket->getQuantityList())); // float(3) - количество товаров в корзине
var_dump(count($basket->getQuantityList())); // int(2) - количество позиций в корзине
```



### ```\Bitrix\Catalog\Product\Basket::addProduct```

> Для публичных компонентов

<details>
<summary>Добавление в корзину и ее обновление </summary>

```php
use Bitrix\Sale;

$siteId = 's1';
$fUserId = \Bitrix\Sale\FUser::getId();
$productId = 21;

$res = array();
$product = array(
    'PRODUCT_ID' => 31,
    'QUANTITY' => 7,
    /* если нужно использовать свойства корзины
    'PROPS' => array(
        array(
            "NAME" => "Номер конфигурации",
            "CODE" => "HASH",
            "VALUE" => $hash,
            "SORT" => "100",
        ),
        array(
            "NAME" => "Уникальный идентификатор",
            "CODE" => "TIMESTAMP",
            "VALUE" => $uniqueId,
            "SORT" => "100",
        ),
    ),
    */
);
/* если нужно добавить товар с уникальной ценой, которая
будет браться не из каталога и не будет впоследствии меняться */
$rewriteFields = array(
	'PRICE'=> 0,
	'CUSTOM_PRICE'=>'Y',
	'PRODUCT_PROVIDER_CLASS'=>'', // это поле необходимо при 'CUSTOM_PRICE'=>'Y', иначе будет отображаться скидка от цены товара c PRODUCT_ID
	'CURRENCY'=>'RUB', // это нужно когда не указан 'PRODUCT_PROVIDER_CLASS'
);
$options = [];

$basketResult = \Bitrix\Catalog\Product\Basket::addProduct($product /*, $rewriteFields  ,  $options*/);
if ($basketResult->isSuccess())
{
    $res['success'] = true;
    $data = $basketResult->getData();
    /*
    Array (
          [ID] => 3 // basket id
          )
    */
    $basket = \Bitrix\Sale\Basket::loadItemsForFUser(
        \Bitrix\Sale\Fuser::getId(),
        \Bitrix\Main\Context::getCurrent()->getSite() // Примечание: getSite работает только в публичной части.
    );
    // Пересчет с учетом купонов и скидок
    // $refreshStrategy = \Bitrix\Sale\Basket\RefreshFactory::create(\Bitrix\Sale\Basket\RefreshFactory::TYPE_FULL);
    // $basket->refresh($refreshStrategy);
    $basket->refresh();

    $basket->save();
}
else
{
    $res['success'] = false;
    $res['error'] = $basketResult->getErrorMessages();
}
```

</details>

### ```$basket->createItem()```

<details>
<summary>Добавление/обновление товара в корзине </summary>

> аналог ```CSaleBasket::Add```

```php
use \Bitrix\Sale;

$productId = 7;
$quantity = 1;

$basket = Sale\Basket::loadItemsForFUser(Sale\Fuser::getId(), Bitrix\Main\Context::getCurrent()->getSite());

$properties['COLOR'] = array(
    'NAME' => 'Цвет',
    'CODE' => 'COLOR',
    'VALUE' => 'black',
    'SORT' => 100
);

//создаём новый товар в корзине
$item = $basket->createItem('catalog', $productId);

$item->setFields(array(
    'QUANTITY' => $quantity,
    'CURRENCY' => Bitrix\Currency\CurrencyManager::getBaseCurrency(),
    'LID' => Bitrix\Main\Context::getCurrent()->getSite(),
    'PRODUCT_PROVIDER_CLASS' => 'CCatalogProductProviderCustom',
));

$basket->save();

/*
$basketPropertyCollection = $item->getPropertyCollection();
$basketPropertyCollection->setProperty($properties);
$basketPropertyCollection->save();
*/
```

</details>


> Получение записи по ID и удаление записи из корзины (аналог ```CSaleBasket::Delete```)

```php
$basket->getItemById($id)->delete();
$basket->save();
```


### ```Sale\BasketItem```

> Товары в корзине представлены в виде коллекции объектов класса ```Bitrix\Sale\BasketItem```

```php
$basketItems = $basket->getBasketItems(); // массив объектов Sale\BasketItem
```

```Sale\Basket``` реализует интерфейсы ```\ArrayAccess```, ```\Countable``` и ```\IteratorAggregate```, поэтому с объектом корзины можно обращаться как с массивом, получая товары в корзине по индексу или перебирая записи с помощью ```foreach```. 

```php
foreach ($basket as $basketItem) {
    echo $basketItem->getField('NAME') . ' - ' . $basketItem->getQuantity() . '<br />';
}
```

> Информация о товарах в корзине

```php
$item = $basketItems[0];
$item->getId();         // ID записи в корзине
$item->getProductId();  // ID товара
$item->getPrice();      // Цена за единицу
$item->getQuantity();   // Количество
$item->getFinalPrice(); // Сумма
$item->getWeight();     // Вес
$item->getField('NAME');// Любое поле товара в корзине
$item->canBuy();        // true, если доступно для покупки
$item->isDelay();       // true, если отложено
```

> Также из записи можно получить другие сущности

```php
$item->getPropertyCollection(); // Свойства товара в корзине, коллекция объектов Sale\BasketPropertyItem, см. ниже
$item->getCollection();         // Корзина, в которой лежит товар
```

> Действия над записями

```php
$item->setField('QUANTITY', $quantity); // Изменение поля
$item->setFields(array(
    'QUANTITY' => $quantity,
    'CUSTOM_PRICE' => $customPrice,
)); // Изменение полей

$item->delete(); // Удаление
$item->save();   // Сохранение изменения, можно использовать и $basket->save();
```

<details>
<summary> Есть ли товар в корзине для текущ. покупателя </summary>

```php
// Есть ли товар в корзине для текущ. покупателя
$siteId = 's1';
$fUserId = \Bitrix\Sale\FUser::getId();
$productId = 21;
$productByBasketItem = null;
$bProductInBasket = false;

$basket = \Bitrix\Sale\Basket::loadItemsForFUser($fUserId, $siteId);
$basketItems = $basket->getBasketItems();

if($basketItems) {
    foreach($basketItems as $basketItem) {
        if($basketItem->getField('PRODUCT_ID') == $productId) {
            $productByBasketItem = $basketItem;
            $bProductInBasket = true;
            break;
        }
    }
}

pre($bProductInBasket); // Булево значение
pre($productByBasketItem->getId()); // Сам объект
```

</details>

### ```Sale\BasketPropertiesCollection```

У товара в корзине можно получить коллекцию свойств - объект ```Bitrix\Sale\BasketPropertiesCollection```. Метод ```getPropertyValues``` возвращает массив свойств.

```php
/** Sale\BasketItem $item объект товара в корзине */
$basketPropertyCollection = $item->getPropertyCollection(); 
$basketPropertyCollection->getPropertyValues();
```

> Добавить новое свойство или изменить существующие можно следующим образом:

```php
$basketPropertyCollection->setProperty(array(
    array(
       'NAME' => 'Цвет',
       'CODE' => 'COLOR',
       'VALUE' => 'Кофе с молоком',
       'SORT' => 100,
    ),
));
$basketPropertyCollection->save();
```

> Пример удаления свойства

```php
foreach ($basketPropertyCollection as $propertyItem) {
    if ($propertyItem->getField('CODE') == 'COLOR') {
        $propertyItem->delete();
        break;
    }
}
$basketPropertyCollection->save();
```

<details>
<summary>Перед сохранением заказа, проверить значение свойств заказа и в зависимости от полученного значения откоректировать его</summary>

```php
// Подписываемся на событие в init.php, но лучше выделите под это специальный файл, который подключите в init.php
\Bitrix\Main\EventManager::getInstance()->addEventHandler("sale", "OnSaleOrderBeforeSaved", ["\\MyNameSpace\\OrderEventer", "onOrderSave"]);

// ... и класс с обработчиком в отдельном файле, так же позаботьтесь о подключении его системой

namespace MyNameSpace;

class OrderEventer
{
    public function onOrderSave(Event $event) {
        // получим объект заказа
        $order = $event->getParameter("ENTITY");

        $propertyCollection = $order->getPropertyCollection();

        /** @var \Bitrix\Sale\PropertyValue $obProp */
        foreach ($propertyCollection as $obProp) {
            $arProp = $obProp->getProperty();
            
            // нас интересуют только свойства с кодами "EXPORT_DO", "EXPORT_DO_UR"
            if(!in_array($arProp["CODE"], ["EXPORT_DO", "EXPORT_DO_UR"])) {
                continue;
            }
            
            // Изменим значение свойства на нужное
            if($obProp->getValue() === 'NNN') {
                $obProp->setValue('N');
            } elseif($obProp->getValue() !== 'Y') {
                $obProp->setValue('Y');
            }
        }

    }
}
```

</details>

<details>
<summary>При сохранении заказа, проверяет есть ли свойство PAY_LINK и в зависимости от этого добавляет свойство</summary>

```php
/* дополнение для /bitrix/php_interface/init.php */

$eventManager = \Bitrix\Main\EventManager::getInstance();
$eventManager->addEventHandler(
    'sale',
    'OnSaleOrderSaved',
    'addOrderPropertyPayLink'
);

function addOrderPropertyPayLink(\Bitrix\Main\Event $event) {

    /** @var \Bitrix\Sale\Order $order */
    $order = $event->getParameter("ENTITY");

    $payLinkCode = 'PAY_LINK';
    $serverName = \Bitrix\Main\Context::getCurrent()->getServer()->getServerName();
    $payLinkValue = 'https://' . $serverName . "/pay.php?ORDER_ID=" . $order->getId();

    /** @var \Bitrix\Sale\PropertyValueCollection $propertyCollection */
    $propertyCollection = $order->getPropertyCollection();

    $property = null;
    if($propertyCollection->getItemByOrderPropertyCode($payLinkCode) === null) {
        $property = $propertyCollection->createItem(
            [
                'NAME' => 'Ссылка на оплату',
                'CODE' => $payLinkCode,
                'TYPE' => 'STRING',
            ]
        );
    } else {
        $property = $propertyCollection->getItemByOrderPropertyCode($payLinkCode);
    }

    if($property && $property->getValue() !== $payLinkValue) {
        $property->setField('VALUE', $payLinkValue);
        $order->save();
    }
}
```

</details>

### ORM Classes

Обращаться напрямую к таблице корзины, без использования объектов можно с использованием ORM-класса ```Bitrix\Sale\Internals\BasketTable```. Например, перебрать товары в корзине текущего пользователя:

```php
$basketRes = Sale\Internals\BasketTable::getList(array(
    'filter' => array(
        'FUSER_ID' => Sale\Fuser::getId(), 
        'ORDER_ID' => null,
        'LID' => SITE_ID,
        'CAN_BUY' => 'Y',
    )
));

while ($item = $basketRes->fetch()) {
    var_dump($item);
}
```

> А таким образом можем получить количество и сумму товаров в корзине текущего юзера

```php
$result = Sale\Internals\BasketTable::getList(array(
    'filter' => array(
        'FUSER_ID' => Sale\Fuser::getId(), 
        'ORDER_ID' => null,
        'LID' => SITE_ID,
        'CAN_BUY' => 'Y',
    ),
    'select' => array('BASKET_COUNT', 'BASKET_SUM'),
    'runtime' => array(
        new \Bitrix\Main\Entity\ExpressionField('BASKET_COUNT', 'COUNT(*)'),
        new \Bitrix\Main\Entity\ExpressionField('BASKET_SUM', 'SUM(PRICE*QUANTITY)'),
    )
))->fetch();
```

> Получить свойства товаров в корзине поможет класс ```Bitrix\Sale\Internals\BasketPropertyTable```

```php
$basketPropRes = Sale\Internals\BasketPropertyTable::getList(array(
   'filter' => array(
      "BASKET_ID" => $basketItemId,
   ),
));

while ($property = $basketPropRes->fetch()) {
   var_dump($property);
}
```

> Перебрать товары в корзине текущего пользователя

```php
$basketIterator = BasketTable::getList(array(
    'filter' => array('=FUSER_ID' => Sale\Fuser::getId(), '=ORDER_ID' => null)
));

while ($basketItem = $basketIterator->fetch()) {
    var_dump($basketItem);
}
```

## Events



## Deprecated

<details> 
<summary> GetList в result_modifier.php  в компоненте  catalog.section </summary> 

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

</details>

## Additional

https://burlaka.studio/lab/order_basket_and_so_so/
