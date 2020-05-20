
## Agents
Php ф-ии, которые запускаются с заданной периодичностью (отправка писем, очистка временных разделов и т.д). Вызывается в начале загрузки страницы. 

```CAgent``` - класс для работы с функциями-агентами. 

```Настройки``` -> ```Настройки продукта``` -> ```Агенты```

Особенности:
- Возвращаемое значение это код, используемый при следующем запуске. 
- Не стоит размещать ресурсоемкие операции. 
- Собственные ф-ии-агенты подключаем через init.php
- В агентах не доступна переменная $USER - ее необходимо создавать в агенте. 
- Запуск агентов можно перенести с хитов на cron. Это ускорит сайт. 

## Log
Регистрирует различные события для последующего анализа. 
```CEventLog::Add()```


```Настройки``` -> ```Инструменты``` -> ```Агенты```

## Module Parameters
Настройки модулей хранятся в спец. таблице. Для получения/установки значений используется класс ```COption```
```
GetOptionString()
SetOptionString()
GetOptionInt()
SetOptionInt()
```
```php
$email = COption::GetOptionString("main", "email_from");
echo $email;

COption::SetOptionString("main", "MY_PARAM", "Y");
```

## Example
<details> 
<summary>  Проверка товаров в каталоге без цен, запись в журнал и отправка письма администратору </summary> 

```init.php```

```php
define('CONST_CATALOG_IBLOCK', 4);

if(file_exists($_SERVER["DOCUMENT_ROOT"]."/bitrix/php_interface/include/agent.php")){
    require_once($_SERVER["DOCUMENT_ROOT"]."/bitrix/php_interface/include/agent.php");
}
```

```php_interface->include->agent.php```

```php
function agentCheckProps(){
    CModule::IncludeModule('iblock');

    $resultDB = CIBlockElement::GetList(
        ['CODE' => 'ASC'],
        ['ACTIVE' => 'Y', 'IBLOCK_ID' => CONST_CATALOG_IBLOCK, 'ACTIVE' => 'Y', 'PROPERTY_HDD' =>false ],
        false,
        ['nPageSize' => 50],
        ['IBLOCK_ID', 'ID', 'NAME', 'PROPERTY_HDD']
    );

    while($rs = $resultDB->GetNextElement()){
        $arProps = $rs->GetFields();
        $arItems[] = $arProps;
    }

    //Добавляем в журнал, что есть элементы с отсутствующим св-м
    CEventLog::Add(array(
        "SEVERITY" => "INFO",
        "AUDIT_TYPE_ID" => "CHECK_PRICE", //Свое название
        "MODULE_ID" => "iblock",
        "ITEM_ID" => "",
        "DESCRIPTION" => "Нет цен для ".count($arItems)." элементов."
    ));

    if(count($arItems) > 0){
        // Получаем пользователей, кому будет отправлено письмо
        $filter = array("GROUPS_ID" => array(1));
        $rsUsers = CUser::GetList(($by="personal_country"), ($order="desc"), $filter);
        $arEmails = array();
        while($arUser = $rsUsers->GetNext()){
            $arEmails[] = $arUser['EMAIL'];
        }

        /*
        Добавляем в админке Типы почтовых событий.
        Тип события:	СHECK_CATALOG
        Создать почтовый шаблон и привязать к почтовому событию
        */

        // Метод отправки почтовых уведомлений
        if(count($arEmails) > 0){
            $arEventFields = array(
                "TEXT" => count($arItems),
                "EMAIL" => implode(" , ", $arEmails)
            );
            CEvent::Send("СHECK_CATALOG", SITE_ID, $arEventFields);
        }
    }

return "agentCheckProps();";
}
/*
Добавить агент
Модуль: main
Ф-ия агента: agentCheckProps();
Периодичность: V
Интервал: 120
*/
```

</details>