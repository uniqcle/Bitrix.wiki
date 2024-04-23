* [Заказ (```Sale\Order```)](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#saleorder)
* [Корзина заказа (```Sale\Basket```)](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#salebasket)
* [Свойства заказа (```Sale\PropertyValueCollection```)](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#salepropertyvaluecollection)
* [Оплаты заказа (```Sale\PaymentCollection```)](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#salepaymentcollection)
* [Events](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#events) ```OnSaleOrderBeforeSaved```, ```OnSaleOrderSaved``` 
* [ORM](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#orm)

```\Bitrix\Sale\Order``` - класс для работы с заказами. Он расширяет базовый класс, добавляя работу с оплатами, отгрузками и источниками заказа.

```https://dev.1c-bitrix.ru/api_d7/bitrix/sale/classes/order/index.php```

## ```Sale\Order```

> Получить существующий заказ

```php
/** int $orderId ID заказа */
$order = Sale\Order::load($orderId);

/** mixed $orderNumber номер заказа */
$order = Sale\Order::loadByAccountNumber($orderNumber);
```

> Поля заказа можно получить короткими вызовами

```php
$order->getId(); // ID заказа
$order->getSiteId(); // ID сайта
$order->getDateInsert(); // объект Bitrix\Main\Type\DateTime
$order->getPersonTypeId(); // ID типа покупателя
$order->getUserId(); // ID пользователя

$order->getPrice(); // Сумма заказа
$order->getDiscountPrice(); // Размер скидки
$order->getDeliveryPrice(); // Стоимость доставки
$order->getSumPaid(); // Оплаченная сумма
$order->getCurrency(); // Валюта заказа

$order->isPaid(); // true, если оплачен
$order->isAllowDelivery(); // true, если разрешена доставка
$order->isShipped(); // true, если отправлен
$order->isCanceled(); // true, если отменен
```

> Также любое поле получить по имени

```php
$order->getField("ORDER_WEIGHT"); // Вес заказа
$order->getField('PRICE'); // Сумма заказа
// Изменение поля:
$order->setField('USER_DESCRIPTION', 'Комментарий к заказу');
$order->save();
```

Список доступных полей можно получить, вызвав ```$order->getAvailableFields()```.

Заказ имеет связь один-ко-многим с несколькими объектами в виде коллекций - коллекция товаров в корзине (```Sale\Basket```), коллекция отгрузок (```Sale\ShipmentCollection```), коллекция оплат (```Sale\PaymentCollection```) и коллекция свойств заказа (```Sale\PropertyValueCollection```).

> Самый простой способ получить список способов доставки и оплаты - короткие вызовы:

```php
$paymentIds = $order->getPaymentSystemId(); // массив id способов оплат
$deliveryIds = $order->getDeliverySystemId(); // массив id способов доставки
```

> Чтобы получить список примененных к заказу скидок, нужно вызвать:

```php
$discountData = $order->getDiscount()->getApplyResult();
```

В массиве ```$discountData['DISCOUNT_LIST']``` содержится список скидок, в ```$discountData['COUPON_LIST']``` содержится список купонов. Т.к. скидки можно отключать в админке, следует проверять поле APPLY: если Y - скидка/купон применёны, если N - были отключены менеджером.

<details> 
<summary> Работа с заказом </summary>

```php
use Bitrix\Sale;

$order = Sale\Order::load($orderId);

//fields
$order->getId();
$order->getSiteId();
$order->getDateInsert();
$order->getPersonTypeId();
$order->getUserId();

$order->getPrice();
$order->getDiscountPrice();
$order->getDeliveryPrice();
$order->getSumPaid();
$order->getCurrency();

$order->isPaid();
$order->isAllowDelivery();
$order->isShipped();
$order->isCanceled();

$allFields = $order->getAvailableFields();
$order->getField("ORDER_WEIGHT");
$order->getField('PRICE');

//change
$order->setField('USER_DESCRIPTION', 'Comment');
$order->save();

//payments and deliveries
$paymentIds = $order->getPaymentSystemId();
$deliveryIds = $order->getDeliverySystemId();

//discounts
$discountData = $order->getDiscount()->getApplyResult();

//basket
$order->setBasket($basket);
$basket = $order->getBasket();
```

</details>

## ```Sale\Basket```

> Привязать и получить корзину заказа

```php
$order->setBasket($basket);
$basket = $order->getBasket();
```

## ```Sale\PropertyValueCollection```

Свойства заказа - объекты ```Bitrix\Sale\PropertyValue``` - собраны в коллекции ```propertyCollection```

```php
$propertyCollection = $order->getPropertyCollection();
```

> Получить значения всех свойств и группы свойств 

```php
$ar = $propertyCollection->getArray(); // массив ['properties' => [..], 'groups' => [..] ];
$ar = $propertyCollection->getGroups(); // массив групп
$ar = $propertyCollection->getGroupProperties($groupId); // массив свойств, относящихся к группе
```

У многих свойств заказа есть определенное встроенное назначение (атрибуты ```IS_EMAIL```, ```IS_PAYER```, ```IS_LOCATION```, ```IS_LOCATION4TAX```, ```IS_PROFILE_NAME```, ```IS_ZIP```, ```IS_PHONE```, ```IS_ADDRESS```).  

```php
$emailPropValue = $propertyCollection->getUserEmail()->getValue();
$namePropValue  = $propertyCollection->getPayerName()->getValue();
$locPropValue   = $propertyCollection->getDeliveryLocation()->getValue();
//$taxLocPropValue = $propertyCollection->getTaxLocation()->getValue();
$profNamePropVal = $propertyCollection->getProfileName()->getValue();
//$zipPropValue   = $propertyCollection->getDeliveryLocationZip()->getValue();
$phonePropValue = $propertyCollection->getPhone()->getValue();
$addrPropValue  = $propertyCollection->getAddress()->getValue();
```

> Получить значение свойства по ID

```php
$somePropValue = $propertyCollection->getItemByOrderPropertyId($orderPropertyId);
```

В любом случае получаем значение свойства - экземпляр класса ```Bitrix\Sale\PropertyValue```. Из него мы можем получить значение свойства:

```php
$somePropValue->getValue(); // значение свойства
$somePropValue->getViewHtml(); // представление значения в читаемом виде (напр. для местоположения - путь страна, регион, город)
```

> И информацию о самом свойстве:

```php
$arProp  = $somePropValue->getProperty(); // массив данных о самом свойстве
$propId  = $somePropValue->getPropertyId(); // ID свойства
$propName = $somePropValue->getName(); // Название
$isRequired = $somePropValue->isRequired(); // true, если свойство обязательное
$propPerson = $somePropValue->getPersonTypeId(); // Тип плательщика
$propGroup  = $somePropValue->getGroupId(); // ID группы
```

> Чтобы изменить значение свойства следует вызвать метод ```setValue``` и сохранить сущность

```php
$somePropValue->setValue("value");
$order->save(); 
// можно $somePropValue->save(), но пересчета заказа не произойдёт
```

<details> 
<summary> Добавляем свойства к заказу </summary>

```php
class KpbSaleHandlers
{
   static function onSaleOrderBeforeSaved(\Bitrix\Main\Event $event)
   {
      $parameters = $event->getParameters();
      $order = $parameters['ENTITY'];
      if (!$order instanceof \Bitrix\Sale\Order)
      {
         return new \Bitrix\Main\EventResult(
            \Bitrix\Main\EventResult::ERROR,
            new \Bitrix\Sale\ResultError('Неверный объект заказа', 'SALE_EVENT_WRONG_ORDER'),
            'sale'
         );
      }
      $properties = $order->getPropertyCollection();
      $hash = $properties->getItemByOrderPropertyId(KPB::ORDER_HASH_PROP_ID);
      if ((string)$hash->getValue() == '')
      {
         $hash->setValue(md5(serialize($order)).md5(time()));
      }
   }
}
```

</details>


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

<details>
<summary>Обновление свойств заказов</summary>

```php
//Скрипт проходит по всем заказам, выбирает пользователя, и на основании его привязки к городу обновляет свойство заказа «страна».
if(php_sapi_name() !== 'cli') die('Access denied'); // только по расписанию из CLI
 
$_SERVER['DOCUMENT_ROOT'] = dirname(__DIR__);
 
define('LANGUAGE_ID', 's1');
define('NO_KEEP_STATISTIC', true);
define('NOT_CHECK_PERMISSIONS', true);
require($_SERVER['DOCUMENT_ROOT'].'/bitrix/modules/main/include/prolog_before.php');
 
class OrdersUpdater {
 
  private $propertyId = 10;         // код свойства для обновления
  public static $countries = array( // маппинг кодов
    26    => 'Россия',
    8     => 'Казахстан',
    1     => 'Белоруссия',
    105   => 'Украина'
  );
 
  public function __construct() {
    if(!(CModule::IncludeModule('sale') && CModule::IncludeModule('iblock'))) throw new
      Exception('Необходимы модули магазина и инфоблок', 1);
  }
 
  public function run() {
    $orderList = CSaleOrder::GetList(array('ID'=>'DESC'), $arFilter = array(), false, false, array('ID'));
    while ($order = $orderList->Fetch()) {
      try {
        $orderId = $order['ID'];
        $this->updateOrder($orderId);
      } catch (Exception $e) {
        fwrite(STDERR, $e->getMessage() . PHP_EOL);
      }
      echo 'Done: ' . $orderId . PHP_EOL;
    }
  }
 
  private function updateOrder($orderId) {
      $orderList = CSaleOrder::GetList(array('ID'=>'DESC'), $arFilter = array('ID' => $orderId), false,
        false, array('ID', 'USER_ID'));
      if($orderList->SelectedRowsCount() != 1) throw new Exception('No such order: ' . $orderId, 1);
      $order = $orderList->Fetch();
 
      $userList = CUser::GetByID($order['USER_ID']);
      if($userList->SelectedRowsCount() != 1) throw new Exception('No such user: ' . $order['USER_ID'], 1);
      $user = $userList->Fetch();
 
      $countryName = $this->getCountryName($user);
 
      $this->setProperty($orderId, $countryName);
  }
 
  private function setProperty($orderId, $value) {
    $propsList = CSaleOrderPropsValue::GetList('ID', 'ASC', array('ORDER_ID' => $orderId,
      'ORDER_PROPS_ID' => $this->propertyId));
    if($propsList->SelectedRowsCount() == 1) {
      $prop = $propsList->Fetch();
      $arFields = array('VALUE' => $value);
      $ret = CSaleOrderPropsValue::Update($prop['ID'], $arFields);
      if(!$ret) throw new Exception('Can not update order: ' . $orderId, 1);
    } else {
      $ret = CSaleOrderPropsValue::Add(array(
        'ORDER_ID' => $orderId,
        'ORDER_PROPS_ID' => $this->propertyId,
        'NAME' => 'Страна',
        'CODE' => 'COUNTRY',
        'VALUE' => $value,
      ));
      if(!$ret) throw new Exception('Can not add property to order: ' . $orderId, 1);
    }
  }
 
  private function getCountryName($user) {
    $arFilter = array('IBLOCK_ID' => COUNTRY_IBLOCK_ID, 'ID' => $user['UF_CITY'], 'INCLUDE_SUBSECTIONS' => 'Y');
 
    $locationList = CIBlockElement::GetList(array(), $arFilter, false, false,
      array('ID', 'IBLOCK_SECTION_ID', 'IBLOCK_ID', 'NAME'));
    if($locationList->SelectedRowsCount() != 1) throw new Exception('No such location: ' . $user['UF_CITY'], 1);
    $location = $locationList->Fetch();
 
    $treeList = CIBlockSection::GetNavChain(COUNTRY_IBLOCK_ID, $location['IBLOCK_SECTION_ID']);
    $level1 = $treeList->Fetch();
 
    if(array_key_exists($level1['ID'], self::$countries)) return $level1['NAME'];
 
    throw new Exception("No country: " . $level1['ID'], 1);
  }
 
}
 
$OrdersUpdater = new OrdersUpdater();
$OrdersUpdater->run();
```

</details>

## ```Sale\PaymentCollection```

```php
$paymentCollection = $order->getPaymentCollection();
```

> Из коллекции оплат также можно получить информацию об оплате, что и из объекта заказа. Оплата с внутреннего счета также считается одной из оплат:

```php
$paymentCollection->isPaid(); // true, если все оплаты оплачены
$paymentCollection->hasPaidPayment(); // true, если хотя бы одна оплата оплачена
$paymentCollection->getPaidSum(); // оплаченная сумма
$paymentCollection->isExistsInnerPayment(); // true, если осуществлена оплата с внутреннего счета
```

> Коллекция содержит объекты оплаты Sale\Payment с информацией об оплатах:

```php
foreach ($paymentCollection as $payment) {
    $sum = $payment->getSum(); // сумма к оплате
    $isPaid = $payment->isPaid(); // true, если оплачена
    $isReturned = $payment->isReturn(); // true, если возвращена

    $ps = $payment->getPaySystem(); // платежная система (объект Sale\PaySystem\Service)
    $psID = $payment->getPaymentSystemId(); // ID платежной системы
    $psName = $payment->getPaymentSystemName(); // название платежной системы
    $isInnerPs = $payment->isInner(); // true, если это оплата с внутреннего счета
}
```

Оплатить или вернуть оплату можно методами ```setPaid()```, ```setReturn()```

```php
$onePayment = $paymentCollection[0];
$onePayment->setPaid("N"); // отмена оплаты
$onePayment->setPaid("Y"); // оплата
$onePayment->setReturn("Y"); // возврат (деньги возвращаются на внутренний счет или в платежную систему, если обработчик реализует интерфейс Sale\PaySystem\IRefund)
// после любых действий нужно сохранить сущность:
$order->save();
```

> Инициировать оплату (вывести шаблон оплаты: форму, кнопку и т.п.) 

```php
$service = Sale\PaySystem\Manager::getObjectById($onePayment->getPaymentSystemId());
$context = \Bitrix\Main\Application::getInstance()->getContext();
$service->initiatePay($onePayment, $context->getRequest());
```

<details> 
<summary> Пример оформления заказа с POST запросом </summary>

```php
if (isset($_POST['name']))
{
	require($_SERVER["DOCUMENT_ROOT"]."/bitrix/modules/main/include/prolog_before.php");
	CModule::IncludeModule("catalog");
	CModule::IncludeModule("sale");

	global $USER;
	$message = $_REQUEST['message'];
	$name = $_REQUEST['name'];
	$email = $_REQUEST['email'];
	$phone = $_REQUEST['phone'];
	$address = $_REQUEST['address'];
	$kind = $_REQUEST['kind'];
	$productID = $_REQUEST['product'];
	if ($productID=="" || !is_numeric($productID) || $productID<=0) die ("Что-то пошло не так. Возможно вы робот");
	$siteId = Context::getCurrent()->getSite();
	$currencyCode = CurrencyManager::getBaseCurrency();
	if ($USER->isAuthorized())
	{
		$userId=$USER->GetId();
	}
	else
	{
		$userId=\CSaleUser::GetAnonymousUserID();
		$USER->Authorize($userId);
	}
	$order = Order::create($siteId, $userId);
	$order->setPersonTypeId(1);
	$order->setField('CURRENCY', $currencyCode);
	if ($message) {
    	$order->setField('USER_DESCRIPTION', $message); // Устанавливаем поля комментария покупателя
	}
//привязываем товар к заказу
	$basket = Basket::create($siteId);
	$item = $basket->createItem('catalog', $productID);
	$item->setFields(array(
    	'QUANTITY' => 1,
    	'CURRENCY' => $currencyCode,
    	'LID' => $siteId,
    	'PRODUCT_PROVIDER_CLASS' => '\CCatalogProductProvider',
	));
	$order->setBasket($basket);
	// Создаём одну отгрузку и устанавливаем способ доставки - "Без доставки" (он служебный)
	$shipmentCollection = $order->getShipmentCollection();
	$shipment = $shipmentCollection->createItem();
	$service = Delivery\Services\Manager::getById(Delivery\Services\EmptyDeliveryService::getEmptyDeliveryServiceId());
	$shipment->setFields(array(
    	'DELIVERY_ID' => $service['ID'],
    	'DELIVERY_NAME' => $service['NAME'],
	));
	$shipmentItemCollection = $shipment->getShipmentItemCollection();
	$shipmentItem = $shipmentItemCollection->createItem($item);
	$shipmentItem->setQuantity($item->getQuantity());
	// Создаём оплату
	$paymentCollection = $order->getPaymentCollection();
	$payment = $paymentCollection->createItem();
	$paySystemService = PaySystem\Manager::getObjectById(21);
	$payment->setFields(array(
		'PAY_SYSTEM_ID' => $paySystemService->getField("PAY_SYSTEM_ID"),
    	'PAY_SYSTEM_NAME' => $paySystemService->getField("NAME"),
		'SUM'=>$order->getPrice(),
		'PS_STATUS_MESSAGE'=>'Tinkoff Processed',
	));
	// Устанавливаем свойства
	$propertyCollection = $order->getPropertyCollection();
	$phoneProp = $propertyCollection->getPhone();
	$phoneProp->setValue($phone);
	$nameProp = $propertyCollection->getPayerName();
	$nameProp->setValue($name);
	$emailProp = $propertyCollection->getUserEmail();
	$emailProp->setValue($email);
	// Сохраняем
	$order->doFinalAction(true);
	$result = $order->save();
	$orderid=$order->getId();	
	//addmessage2log($orderid);
	$paymentid=$payment->getId();
	localredirect('/personal/order/payment_do/?ORDER_ID='.$orderid.'&PAYMENT_ID='.$paymentid);
}
```

</details>

<details> 
<summary> Пример оформления заказа в D7 </summary>

```php
use Bitrix\Main\Context,
    Bitrix\Currency\CurrencyManager,
    Bitrix\Sale\Order,
    Bitrix\Sale\Basket,
    Bitrix\Sale\Delivery,
    Bitrix\Sale\PaySystem;

global $USER;

Bitrix\Main\Loader::includeModule("sale");
Bitrix\Main\Loader::includeModule("catalog");

// Допустим некоторые поля приходит в запросе
$request = Context::getCurrent()->getRequest();
$productId = $request["PRODUCT_ID"];
$phone = $request["PHONE"];
$name = $request["NAME"];
$comment = $request["COMMENT"];

$siteId = Context::getCurrent()->getSite();
$currencyCode = CurrencyManager::getBaseCurrency();

// Создаёт новый заказ
$order = Order::create($siteId, $USER->isAuthorized() ? $USER->GetID() : 539);
$order->setPersonTypeId(1);
$order->setField('CURRENCY', $currencyCode);
if ($comment) {
    $order->setField('USER_DESCRIPTION', $comment); // Устанавливаем поля комментария покупателя
}

// Создаём корзину с одним товаром
$basket = Basket::create($siteId);
$item = $basket->createItem('catalog', $productId);
$item->setFields(array(
    'QUANTITY' => 1,
    'CURRENCY' => $currencyCode,
    'LID' => $siteId,
    'PRODUCT_PROVIDER_CLASS' => '\CCatalogProductProvider',
));
$order->setBasket($basket);

// Создаём одну отгрузку и устанавливаем способ доставки - "Без доставки" (он служебный)
$shipmentCollection = $order->getShipmentCollection();
$shipment = $shipmentCollection->createItem();
$service = Delivery\Services\Manager::getById(Delivery\Services\EmptyDeliveryService::getEmptyDeliveryServiceId());
$shipment->setFields(array(
    'DELIVERY_ID' => $service['ID'],
    'DELIVERY_NAME' => $service['NAME'],
));
$shipmentItemCollection = $shipment->getShipmentItemCollection();
$shipmentItem = $shipmentItemCollection->createItem($item);
$shipmentItem->setQuantity($item->getQuantity());

// Создаём оплату со способом #1
$paymentCollection = $order->getPaymentCollection();
$payment = $paymentCollection->createItem();
$paySystemService = PaySystem\Manager::getObjectById(1);
$payment->setFields(array(
    'PAY_SYSTEM_ID' => $paySystemService->getField("PAY_SYSTEM_ID"),
    'PAY_SYSTEM_NAME' => $paySystemService->getField("NAME"),
));

// Устанавливаем свойства
$propertyCollection = $order->getPropertyCollection();
$phoneProp = $propertyCollection->getPhone();
$phoneProp->setValue($phone);
$nameProp = $propertyCollection->getPayerName();
$nameProp->setValue($name);

// Сохраняем
$order->doFinalAction(true);
$result = $order->save();
$orderId = $order->getId();
```

</details>

<details> 
<summary> Еще пример оформления заказа D7 </summary>

```php
use Bitrix\Sale\Basket;


// Создаем корзину со множеством товаров
/*
 $arItems = array(
    array(
        'PRODUCT_ID' => 8,
        'NAME' => 'Наименование товара',
        'QUANTITY' => 1,
        'PRICE' => 25000,
        'CURRENCY' => 'RUB',
        'CUSTOM_PRICE'=>'Y',
        'PRODUCT_PROVIDER_CLASS' => '',
    ),
    array(
        'PRODUCT_ID' => 7,
        'NAME' => 'Наименование товара',
        'QUANTITY' => 1,
        'PRICE' => 25000,
        'CURRENCY' => 'RUB',
        'CUSTOM_PRICE'=>'Y',
        'PRODUCT_PROVIDER_CLASS' => '',
    )
);

$basket = \Bitrix\Sale\Basket::create(SITE_ID);
foreach ($arItems as $i => $arItem) {
    $basketItem = $basket->createItem("catalog", $arItem['PRODUCT_ID']);
    $basketItem->setFields($arItem);
}

$basket->save();
*/


// Создаем корзину со одним товаров
$productId = 18;
$basket = \Bitrix\Sale\Basket::create(SITE_ID);

$item = $basket->createItem('catalog', $productId);
$item->setFields(array(
    'QUANTITY' => 1,
    'CURRENCY' => 'RUB',
    'LID' => SITE_ID,
    'PRODUCT_PROVIDER_CLASS' => '\CCatalogProductProvider',
));

$basket->save();



$userId = 1;        // Заказ под admin
$personTypeId = 1; // Тип плательщика


// создаем заказ, связываем корзину с заказом (перерасчет происходит автоматически)
$order = \Bitrix\Sale\Order::create(SITE_ID, $userId);
$order->setPersonTypeId($personTypeId);
$order->setBasket($basket);


// создаём отгрузку заказа
$shipmentCollection = $order->getShipmentCollection();
$shipment = $shipmentCollection->createItem(
    \Bitrix\Sale\Delivery\Services\Manager::getObjectById(3) // 3 - ID службы доставки
);
$shipmentItemCollection = $shipment->getShipmentItemCollection();

foreach ($basket as $basketItem) {
    $item = $shipmentItemCollection->createItem($basketItem);
    $item->setQuantity($basketItem->getQuantity());
}


// создаём оплату заказа
$paymentCollection = $order->getPaymentCollection();
$payment = $paymentCollection->createItem(
    \Bitrix\Sale\PaySystem\Manager::getObjectById(2)
);
$payment->setField("SUM", $order->getPrice());
$payment->setField("CURRENCY", $order->getCurrency());

// сохраняем все параметры заказа
$result = $order->save();
```

</details>

<details> 
<summary> Обновление заказа. Разрешения отгрузки </summary>

```php
// получаем объект заказа
$order = \Bitrix\Sale\Order::load($orderId);
 
// добавляем комментарий от покупателя
$order->setField('USER_DESCRIPTION', 'Доставить до дому');
 
// получаем объекты отгрузки
$shipmentCollection = $order->getShipmentCollection();
 
foreach ($shipmentCollection as $shipment) {
    if (!$shipment->isSystem()) {
        $shipment->allowDelivery(); // разрешаем отгрузку
    }
}
 
// сoхраняем изменения заказа
$result = $order->save();
if ($result->isSuccess()) {
    echo 'Изменения сохранены успешно!';
} else {
    echo $result->getError();
}
```


</details>

<details> 
<summary> Количество заказов пользователя </summary>

```php
$dbOrders = \Bitrix\Sale\Order::getList(array(
	'filter' => array('USER_ID' => $userId),
	'group' => array('COUNT' => 'USER_ID'),
	'select' => array('CNT'),
	'runtime' => array(
		new \Bitrix\Main\Entity\ExpressionField('CNT', 'COUNT(*)')
	)
));
if ($arOrders = $dbOrders->fetch()) {
	echo $arOrders['CNT'];
}
```

</details>

## Events 

```OnSaleOrderBeforeSaved``` Происходит в самом начале процесса сохранения.

```OnSaleOrderSaved``` Происходит в конце сохранения, когда заказ и все связанные сущности уже сохранены.

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'sale',
    'OnSaleOrderBeforeSaved',
    array('CustomBasket', 'updateCustomBasket'));

class CustomBasket{

    public function updateCustomBasket(\Bitrix\Main\Event $event){
        $fields = $event->getParameter("fields");

        file_put_contents($_SERVER["DOCUMENT_ROOT"]."/logs/basket.log", var_export( $event, true)."\n\r", FILE_APPEND );
    }
}
```

## ORM

```php
// Получение свойств заказа
$props = Bitrix\Sale\Internals\OrderPropsValueTable::getList([
    'filter' => [
        'ORDER_ID' => $orderId
    ]
])->fetchAll();
```


https://it-svalka.ru/blog/bitrix/rabota-s-zakazom-1s-bitriks-d7/

https://it-svalka.ru/blog/bitrix/sozdanie-zakaza-v-1s-bitriks-d7/