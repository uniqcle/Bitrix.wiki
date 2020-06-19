[CUser](https://dev.1c-bitrix.ru/api_help/main/reference/cuser/index.php) - класс для работы с пользователями.
[User Events](https://dev.1c-bitrix.ru/api_help/main/events/index.php)

<details> 
<summary>  Methods </summary> 

```php
$USER->GetID()
$USER->GetLogin()
$USER->GetFullName()
$USER->GetFirstName()
$USER->GetLastName()
$USER->GetEmail()
$USER->GetParam("EMAIL")
```

</details>

```php
// Получим массив групп пользователя ID=12
$arGroups = CUser::GetUserGroup(12);
pre($arGroups);

// Получим массив групп текущего пользователя
global $USER;
$arGroups = $USER->GetUserGroupArray();
pre($arGroups);

// Авторизован ли пользователь
global $USER;
if ($USER->IsAuthorized()) echo "Вы авторизованы!";

// Принудительно авторизуемся под админом:
global $USER;
$USER->Authorize(1);

// Если пользователь админ
if ($USER->IsAdmin()){
// действие
}

// Принудительно разлогинемся
global $USER;
$USER->Logout();

// Данные текущего пользователя
global $USER;

$USER->ChangePassword("admin", "WRD45GT", "123456", "123456"); //логин, контрольная строка, новый пароль, подтверждение

if ($USER->IsAuthorized()) echo "Вы авторизованы!";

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

// Восстановление пароля
<?$APPLICATION->IncludeComponent( "bitrix:system.auth.forgotpasswd",
".default",
Array()
);?>
```