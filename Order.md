https://nesbit.xyz/blog/bitrix-d7/zakaz-v-bitriks-d7/

https://mrcappuccino.ru/blog/post/work-with-order-bitrix-d7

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

https://dev.1c-bitrix.ru/support/forum/forum6/topic85695/