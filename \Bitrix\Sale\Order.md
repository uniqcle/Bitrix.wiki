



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