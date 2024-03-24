> OLD Ядро
```php
$result = CGroup::GetList('ID', 'sort', array('ID' => '1'));
//группа пользователей по фильтру:
while($row = $result -> fetch()){
	debug($row);;
}

CModule::IncludeModule("iblock");

$resultIB = CIBlockElement::GetList(
	false,
	array("ID" => '241'), false, false, array("NAME"));

while($row = $resultIB-> fetch()){
	debug($row);
}
```

> ORM D7

```php
//группа пользователей по фильтру:
$resultUsers = \Bitrix\Main\GroupTable::getList(array(
	'select' => ['NAME'],
	'filter' => ['ID' => '1']
));

while($row = $resultUsers-> fetch()){
	debug($row);
}

\Bitrix\Main\Loader::includeModule("iblock");
//Элемент инфоблока по фильтру
$resultIBD7 = \Bitrix\Iblock\ElementTable::getList(array(
	'select' => array('NAME'),
	'filter' => array('ID' => '241')
));

while($row = $resultIBD7 -> fetch()){
	debug($row);
}
```