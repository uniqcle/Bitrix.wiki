### ```getList()```

> User Table ```\Bitrix\Main\GroupTable::GetList(array())```

<details> 
<summary> Выборка групп пользователей по фильтру </summary> 

```php
$result = \Bitrix\Main\GroupTable::GetList( array(
    'select' => array('NAME'),
    'filter' => array('ID' => 1)
));

while($row = $result->fetch() ){
    pre($row);
}
```

</details>


<details> 
<summary>  Проверить принадлежность пользователя к группе </summary> 

Одним методом ```$USER->GetUserGroupArray()``` получаем группы пользователя, а с помощью ```\Bitrix\Main\GroupTable::getList()``` достаем ID группы по её символьному коду

```php
global $USER;

$dbGroup = \Bitrix\Main\GroupTable::getList(array(
	'filter' => array("STRING_ID" => 'LE_GROUP')
));
if ($arGroup = $dbGroup->Fetch()) {
	if (in_array($arGroup['ID'], $USER->GetUserGroupArray())) {
		// Пользователь в группе LE_GROUP
	}
}
```

</details>

<details> 
<summary> Выборка групп пользователей по фильтру </summary> 

```php
$result = \Bitrix\Main\GroupTable::GetList( array(
    'select' => array('NAME'),
    'filter' => array('ID' => 1)
));

echo 'Группа пользователей по фильтру: ' . '</br>';

while($row = $result->fetch() ){
    pre($row);
}
```

</details>