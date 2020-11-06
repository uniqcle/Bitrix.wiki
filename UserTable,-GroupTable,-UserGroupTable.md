* [```\Bitrix\Main\UserTable```](https://github.com/uniqcle/Bitrix/wiki/UserTable,-GroupTable,-UserGroupTable#bitrixmainusertable) - класс для работы с пользователями.
* [```\Bitrix\Main\UserFieldTable```](https://github.com/uniqcle/Bitrix/wiki/UserTable,-GroupTable,-UserGroupTable#bitrixmainuserfieldtable) работа с пользовательскими полями
* [```\Bitrix\Main\GroupTable```]()
* [```\Bitrix\Main\UserGroupTable```]()


## ```\Bitrix\Main\UserTable```

### ```getList()```

> Вытаскиваем поля пользователя

```php
$dbUser = \Bitrix\Main\UserTable::getList(array(
	'select' => array('ID', 'NAME', 'PERSONAL_PHOTO', 'PERSONAL_WWW'),
	'filter' => array('ID' => $USER->GetID())
));
if ($arUser = $dbUser->fetch()){
	var_dump($arUser);
}
```

> Выборка трех последних авторизовавшихся пользователей

```php
$result = \Bitrix\Main\UserTable::getList(array(
    'select' => array('ID','SHORT_NAME'), // выберем идентификатор и генерируемое (expression) поле SHORT_NAME
    'order' => array('LAST_LOGIN'=>'DESC'), // все группы, кроме основной группы администраторов,
    'limit' => 3
));

while ($arUser = $result->fetch()) {
    print_r($arUser);
}
// Результаты могут включать "UF_" поля, но по умолчанию они не возвращаются, их надо специально указывать
$user = \Bitrix\Main\UserTable::getList(array(
    'filter' => array('=ID' => $userId,  ),
    'limit'=>1,
    'select'=>array('*','UF_TYPE'),
))->fetch();
```

```php
// Выборка количества активных пользователей на сайте
echo \Bitrix\Main\UserTable::getActiveUsersCount();

//Получение массива идентификаторов активных групп пользователя
print_r(\Bitrix\Main\UserTable::getUserGroupIds($GLOBALS['USER']->GetID()));
```

## ```\Bitrix\Main\UserFieldTable```

## ```\Bitrix\Main\GroupTable```

## ```\Bitrix\Main\UserGroupTable```

https://estrin.pw/bitrix-d7-snippets/users/

https://g-rain-design.ru/blog/posts/d7-orm-user-group/

https://dev.1c-bitrix.ru/community/webdev/user/55997/blog/12985/

https://blog.budagov.ru/yadro-d7-primery-dokumentatsiya/

https://blog.d-it.ru/dev/work-with-user-groups-on-d7-bitrix/




## Deprecated

[CUser](https://dev.1c-bitrix.ru/api_help/main/reference/cuser/index.php) - класс для работы с пользователями.

[User Events](https://dev.1c-bitrix.ru/api_help/main/events/index.php)

<details> 
<summary>  Deprecated Methods </summary> 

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
</details>
 

