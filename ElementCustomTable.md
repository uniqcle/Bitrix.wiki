### Получение элементов и свойств в виде массива

```php
use \Bitrix\Main\ObjectPropertyException,
	\Bitrix\Main\ArgumentException,
	\Bitrix\Main\SystemException;
use Models\Lists\CarsPropertyValuesTable as CarsTable;

try{
	$arSelect = array("ID",
	                  'IBLOCK_ID',
	                  "NAME",
	                  "ENGINE_VOLUME_" => "ENGINE_VOLUME",
	                  'MANUFACTURER_ID_' => 'MANUFACTURER_ID',
	                  'CITY_ID_' => 'CITY_ID'
	);
	$arFilter = array(
		"ACTIVE" => "Y",
	);

	$cars = \Bitrix\Iblock\Elements\ElementAutoTable::getList(array(
		'select' => $arSelect,
		'filter' =>  $arFilter,
		'order' => array("ACTIVE_FROM" => 'DESC'),
		//'offset' => $offset,
		'limit' => 10,
		'count_total' => true,
	))->fetchAll();

	// получение элементов
	foreach($cars as $car){
		debug($car);

		// получение свойств при привязанных элементах в виде списка
		$markaProperty = \Bitrix\Iblock\Elements\ElementMarkiTable::getByPrimary($car['MANUFACTURER_ID_VALUE'], array(
			'select' => array('ID', 'NAME', 'COUNTRY_' => 'COUNTRY')
		))->fetch();
		debug($markaProperty);

		$cityProperty = \Bitrix\Iblock\Elements\ElementCitiesTable::getByPrimary($car['CITY_ID_VALUE'], array(
			'select' => array('ID', 'NAME')
		))->fetch();
		debug($cityProperty);
	}

} catch ( ObjectPropertyException | ArgumentException | SystemException $e){
	$errorMsg = $e -> getMessage();
	debug($errorMsg);
}


//Array
//(
//	[ID] => 45
//    [IBLOCK_ID] => 22
//    [NAME] => BMW X5
//    [ENGINE_VOLUME_IBLOCK_ELEMENT_ID] => 45
//    [ENGINE_VOLUME_VALUE] => 2.4
//    [MANUFACTURER_ID_IBLOCK_ELEMENT_ID] => 45
//    [MANUFACTURER_ID_VALUE] => 41
//    [CITY_ID_IBLOCK_ELEMENT_ID] => 45
//    [CITY_ID_VALUE] => 37
//)
//Array
//(
//	[ID] => 41
//    [NAME] => BMW
//    [COUNTRY_IBLOCK_ELEMENT_ID] => 41
//    [COUNTRY_VALUE] => Германия
//)
//Array
//(
//	   [ID] => 37
//    [NAME] => Москва
//)
```

### 