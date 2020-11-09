* [Заказ (```Sale\Order```)](https://github.com/uniqcle/Bitrix/wiki/%5CBitrix%5CSale%5COrder#saleorder)

```\Bitrix\Sale\Order``` - класс для работы с заказами. Он расширяет базовый класс, добавляя работу с оплатами, отгрузками и источниками заказа.

```https://dev.1c-bitrix.ru/api_d7/bitrix/sale/classes/order/index.php```

### ```Sale\Order```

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

https://mrcappuccino.ru/blog/post/work-with-order-bitrix-d7