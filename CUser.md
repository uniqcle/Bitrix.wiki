## D7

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

https://estrin.pw/bitrix-d7-snippets/users/

https://g-rain-design.ru/blog/posts/d7-orm-user-group/

https://dev.1c-bitrix.ru/community/webdev/user/55997/blog/12985/

https://blog.budagov.ru/yadro-d7-primery-dokumentatsiya/

https://blog.d-it.ru/dev/work-with-user-groups-on-d7-bitrix/




## Deprecated

[CUser](https://dev.1c-bitrix.ru/api_help/main/reference/cuser/index.php) - класс для работы с пользователями.

[User Events](https://dev.1c-bitrix.ru/api_help/main/events/index.php)

<details> 
<summary>  Methods </summary> 

</details>

```php
// ВАЖНО! Данные текущего пользователя
global $USER;

// Получим массив групп пользователя ID=12
$arGroups = CUser::GetUserGroup(12);
pre($arGroups);

// Получим массив групп текущего пользователя
$arGroups = $USER->GetUserGroupArray();
pre($arGroups);

// Все дополнительные поля
// нет специального метода для получения таких полей как личная информация и рабочая информация, поэтому все через GetList:

$by = "ID";
$order = "ASC";
$rsUser = CUser::GetList(($by="ID"), ($order="desc"), array("ID"=>$USER->GetID()),array("SELECT"=>array("UF_*"));
if ($arUser = $rsUser->Fetch())
pre($arUser);

// Обновление данных пользователя
$user = new CUser;
$fields = Array(
              "NAME" => "Сергей",
              "LAST_NAME" => "Иванов",
              "EMAIL" => "ivanov@microsoft.com";,"> ivanov@microsoft.com",
              "LOGIN" => "ivan",
              "LID" => "ru",
              "ACTIVE" => "Y",
              "GROUP_ID" => array(1,2),
              "PASSWORD" => "123456",
              "CONFIRM_PASSWORD" => "123456",
              "UF_SHOP" => array(11,12,13),
);
$user->Update($ID, $fields);
$strError .= $user->LAST_ERROR;
 
// Фото пользователя
CFile::GetPath($arUser['PERSONAL_PHOTO'])

// Авторизован ли пользователь
if ($USER->IsAuthorized()) echo "Вы авторизованы!";

// Принудительно авторизуемся под админом:
$USER->Authorize(1);

// Если пользователь админ
if ($USER->IsAdmin()){
// действие
}

// Принудительно разлогинемся
$USER->Logout();

$USER->ChangePassword("admin", "WRD45GT", "123456", "123456"); //логин, контрольная строка, новый пароль, подтверждение

// Восстановление пароля
<?$APPLICATION->IncludeComponent( "bitrix:system.auth.forgotpasswd",
".default",
Array()
);?>
```

 

