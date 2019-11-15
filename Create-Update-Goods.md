### Create
```php
//Подключаем нужные модули
use Bitrix\Main\Loader;

Loader::includeModule("iblock");
Loader::includeModule("catalog");

// все переменные для массива определяются как строки и числа
// отдельно стоит описать добавлкение изображений
// детальная картинка (картинка анонса устанавливается так же)
$detailPicture = CFile::MakeFileArray($_SERVER["DOCUMENT_ROOT"]."/img/det_pict.jpg");
// дополнительные картинки
// для их добавления инфоблок должен иметь свойство с кодом "MORE_PHOTO" типа "файл"
$photos = Array(
	"n0" = Array("VALUE" => CFile::MakeFileArray($_SERVER["DOCUMENT_ROOT"]."/img/pict_1.jpg")),
	"n1" = Array("VALUE" => CFile::MakeFileArray($_SERVER["DOCUMENT_ROOT"]."/img/pict_2.jpg")),
	"n2" = Array("VALUE" => CFile::MakeFileArray($_SERVER["DOCUMENT_ROOT"]."/img/pict_3.jpg")),
);

//собираем массив полей
$arFields = Array(
	"IBLOCK_ID"          => $IBlock_ID,
	"IBLOCK_SECTION_ID"  => $section,
	"NAME"               => $name,
	"CODE"               => $code,
	"ACTIVE"             => "Y",
	"DETAIL_TEXT_TYPE"   => "html",
	"DETAIL_TEXT"        => $text,
	"DETAIL_PICTURE"]    => $detailPicture;
	"PROPERTY_VALUES"    => Array(            // массив со свойствами инфоблока
		"ARTNUMBER"  => $artnumber,
		"MORE_PHOTO" => $photos,
	),
);

// создаем объект класса для работы
$obElement = new CIBlockElement();

// добавляем элемент, а ели не получается, то выводим ошибку
$ID = $obElement->Add($arFields);
if( $ID < 1 ) { echo $obElement->LAST_ERROR; }
```
Элемент инфоблока создан. Теперь превращаем его в товар. Для примера зададим товару общее количество и вес.
```php
$productID = CCatalogProduct::add(array("ID" => $ID, "QUANTITY" => $total, "WEIGHT" =>$weight));
```
Даже без цены мы уже получили товар в понимании Битрикса. Просто он "бесценный" и его нельзя продать. Но мы же понимаем, что каждый товар должен иметь свою цену, а возможно и не одну. Потому добавляем их. предположим, что у нас есть базовая цена с ID 1. Для других типов цен порядок такой же.
```php
// добавляем цены нашему товару
// собираем массив
$arFields = Array(
	"CURRENCY"         => "RUB",       // валюта
	"PRICE"            => $price,      // значение цены
	"CATALOG_GROUP_ID" => 1,           // ID типа цены
	"PRODUCT_ID"       => $ID,  // ID товара (элемента инфоблока)
);
// добавляем
CPrice::Add( $arFields );
```
Теперь добавим количество по складам. Пример для склада с ID 1:
```php
$arFields = Array(
	"PRODUCT_ID" => $ID,
	"STORE_ID"   => $storeID,
	"AMOUNT"     => $rest,
);
CCatalogStoreProduct::Add($arFields);
```
### Update
К примеру изменим описание для анонса.
```php
// создаем объект класса для работы
$obElement = new CIBlockElement();
// обновляем элемент
$obElement->Update($ID, Array("PREVIEW_TEXT"=>$text));
```
Работа с продуктом. Изменим значение зарезервированного количества товаров.
```php
CCatalogProduct::Update($ID, array('QUANTITY_RESERVED' => $reserv));
```
Изменение цены. Тут нужно отметить, что при работе с ценами и другими подобными параметрами товаров мы работаем не с товаром, а , в данном случае, с ценовым предложением, которое связано с товаром, но является совершенно отдельной сущностью. Обновим цену с ID 1.
```php
// получаем ID ценового предложения
$ppID = false;
$res = CPrice::GetList( array(), array( "PRODUCT_ID" => $productID, "CATALOG_GROUP_ID" => 1 ) );
if ($arr = $res->Fetch()) {
	$ppID = $arr["ID"];
}
// собираем массив
$arFields = Array(
	"CURRENCY"         => "RUB",       // валюта
	"PRICE"            => $price,      // значение цены
);
if ( $ppID ) {
	// обновляем
	CPrice::Update( $ppID, $arFields );
}
else {
	// добавляем
	CPrice::Add( $arFields );
}
```
Проделаем то же самое для склада с ID 2. При этом все пояснения по ценовому предложению актуальны и здесь.
```php
// получаем ID остатка товара на складе
$sID = false;
$res = CCatalogStoreProduct::GetList( array(), array( "PRODUCT_ID" => $productID, "STORE_ID" => 2 ) );
if ($arr = $res->Fetch()) {
	$sID = $arr["ID"];
}
// собираем массив
$arFields = Array(
	"AMOUNT"     => $rest,
);
if ( $sID ) {
	// обновляем
	CCatalogStoreProduct::Update($sID,$arFields);
}
else {
	// добавляем
	CCatalogStoreProduct::Add($arFields);
}
```