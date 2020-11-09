```PriceTable``` - класс для работы с таблицей ценовых предложений товаров.

Работа с типами цен модуля "Торговый каталог" при помощи классов

```php
\Bitrix\Catalog\PriceTable          //Таблица непосредственно цен на товары
\Bitrix\Catalog\GroupTable         //Таблица типов цен
\Bitrix\Catalog\GroupLangTable    //Таблица языковых параметров типов цен
\Bitrix\Catalog\GroupAccessTable //Таблица прав доступа к типам цен
```

> Выборка всех типов цен

```php
$rsGroup = \Bitrix\Catalog\GroupTable::getList();

while($arGroup=$rsGroup->fetch()){
    print_r($arGroup);
}
```

> Выборка языкозависимого названия типа цены с ```XML_ID='base_price'``` (дополнительно выбираем ID и XML_ID из основной таблицы типов цен) 

```php
$rsGroup = \Bitrix\Catalog\GroupLangTable::getList(array(
    'filter' => array('LANG'=>LANGUAGE_ID,'CATALOG_GROUP.XML_ID'=>'base_price'),
    'select' => array('NAME','XML_ID'=>'CATALOG_GROUP.XML_ID', 'CATALOG_GROUP_ID')
));

if($arGroup=$rsGroup->fetch()){
    print_r($arGroup);
}
```

Выбираем ID групп пользователей, которым доступна цена с ```XML_ID='base_price'```

```php
$rsGroup = \Bitrix\Catalog\GroupAccessTable::getList(array(
    'filter' => array('ACCESS'=>'Y','CATALOG_GROUP.XML_ID'=>'base_price'),
    'select' => array('GROUP_ID')
));

while($arGroup=$rsGroup->fetch()){
    print_r($arGroup);
}
```

> Выборка цены типа XML_ID='base_price' товара с ID=15547

```php
$rsPrice = \Bitrix\Catalog\PriceTable::getList(array(
    'filter'=>array('CATALOG_GROUP.XML_ID'=>'base_price','PRODUCT_ID'=>15547)
));

while($arPrice=$rsPrice->fetch()){
    print_r($arPrice);
}
```


<details> 
<summary>  Функция обновления цены определенного типа у товара </summary> 

```php
function savePrice($catalogGroupId,$price,$productId,$currency='RUB'){
    if(!$catalogGroupId || !$productId || !$currency)
        return array("Неверно заданы параметры");

    $rsP = \Bitrix\Catalog\PriceTable::getList(array(
        'filter' => array('CATALOG_GROUP_ID'=>$catalogGroupId,'PRODUCT_ID'=>$productId),
    ));

    if($arP=$rsP->fetch()){
        if($price) {
            $result = \Bitrix\Catalog\PriceTable::update($arP['ID'],array(
                'PRICE'=>$price,
                'PRICE_SCALE'=>$price,
                'CURRENCY'=>$currency,
            ));
        }  else  {
            $result = \Bitrix\Catalog\PriceTable::delete($arP['ID']);
        }
    } else {
        $result = \Bitrix\Catalog\PriceTable::add(array(
            'CATALOG_GROUP_ID'=>$catalogGroupId,
            'PRODUCT_ID'=>$productId,
            'PRICE'=>$price,
            'PRICE_SCALE'=>$price,
            'CURRENCY'=>$currency,
        ));            
    }
    if($result->isSuccess())  {
        return true;
    } else {
        return $result->getErrorMessages();
    }
}
```

</details>

<details> 
<summary>  Получение цены для отдельной группы пользователей методом query </summary> 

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

## Deprecated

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

Examples

<details>
<summery>Tasks</summery>

* [ПОЛУЧИТЬ ФИНАЛЬНУЮ ЦЕНУ ТОВАРА С УЧЕТОМ СКИДОК](http://sale.megabit24.ru/blog/bitriks0/bitrix-poluchit-finalnuyu-tsenu-tovara-s-uchetom-skidok/)

</details>
