## Modifying ```result_modifier``` & ```component_epilog```

Возможно расширить возможности стандартного компонента
```php
result_modifier.php // Используется для дополнения $arResult. Кэшируется также как и шаблон.
component_epilog.php// Используется для расширения ф-ий компонента. Не кэшируется. 
.parameters.php     // Дополняет визуальные параметры компонента. 
```
<details> 
<summary>  Модификация изображений через result_modifier.php </summary> 

Добавляем в ```.parameters``` шаблон компонента. 
```php
$arTemplateParameters["PICT_H"] = array(
    "NAME" => GetMessage("PICT_H"),
    "TYPE" => "STRING",
    "DEFAULT" => "50",
);

$arTemplateParameters["PICT_W"] = array(
    "NAME" => GetMessage("PICT_W"),
    "TYPE" => "STRING",
    "DEFAULT" => "50",
);
```
Дописываем в ```result_modifier.php```
```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();

foreach($arResult["ITEMS"] as $ID => $Item){

    $file = CFile::ResizeImageGet(
        $Item[PREVIEW_PICTURE]['ID'],
        ["width"=> $arParams["PICT_W"], "height"=> $arParams["PICT_H"]],
        BX_RESIZE_IMAGE_PROPORTIONAL,
        false,
        false,
        false,
        false
    );
    $arResult['ITEMS'][$ID]['PREVIEW_PICTURE'] = $file;
}
```


</details>

<details> 
<summary>  Получение доп.данных для отображения в шаблоне через result_modifier.php </summary> 

Привязываем к статье автора. В шаблоне компонента ```news.detail``` создаем ```result_modifier.php```
```php
$rsUser = CUser::GetByID( $arResult['PROPERTIES']['AUTHOR']['VALUE'] );
$arUser = $rsUser->Fetch();

$arResult['AUTHOR']['NAME'] = $arUser['NAME'];
```

</details>

<details> 
<summary>  Работа с component_epilog.php даже с учетом отключ. кэша </summary> 

Различие ```arResult``` между ```template``` и ```component_epilog``` в том, что в ```template``` получаем из кэша. 
В логике компонента есть метод ```$this->setResultCacheKeys```, куда попадают все свойства которые кэшируются. 
Если нам необходимо получить в ```component_epilog``` получить данные из кэша, то в ```result_modifier.php``` эти свойства необходимо закэшировать с помощью метода ```$cp->setResultCacheKeys```

```result_modifier.php```
```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();

$cp = $this->__component; // Объект компонента

// Сделаем проверку на наличие привязки к пользователю
if( $arResult['PROPERTIES']['AUTHOR']['VALUE'] ) {
    $rsUser = CUser::GetByID($arResult['PROPERTIES']['AUTHOR']['VALUE']);
    $arUser = $rsUser->Fetch();

    $arResult['AUTHOR']['NAME'] = $arUser['NAME'];
    // Кэшируем AUTHOR
    $cp->setResultCacheKeys( array("AUTHOR") );
}
// Создаем новое обрезанное название
$arResult["NAME_10"] = substr( $arResult["NAME"], 0, 10).">>>";

$cp->setResultCacheKeys( array("NAME_10") ); // Закешируем новую переменную
```

```component_epilog```
```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();
// pre($arResult);
$str = $arResult["NAME"] . ' , '. $arResult["NAME_10"];

// Создаем закешированное мета-описание
$APPLICATION->SetPageProperty("description", $str);
```

</details>

Особенности
- $arResult в ```component_epilog``` содержит меньше данных, чем в шаблоне и ```result_modifier.php```. 
- Для дополнения $arResult, доступного в ```component_epilog``` используется API ф-ия ```SetResultCacheKeys()``` в ```result_modifier.php```.
```SetResultCacheKeys()``` ограничивает ключи массива, которые передаются в кэш. 
- ```component_epilog``` подключается после исполнения шаблона, после него могут следовать вызовы API. 
- ```component_epilog``` выполняется на каждом хите, не стоит размещать в него "тяжелый код". 

## Get Linked Elements
#### Простой вариант
В настройках инфоблока добавляем свойство, тип ```Привязка к элементам```

В настройках компонента добавляем
```php
PROPERTY_LINK_GOOD.NAME
PROPERTY_LINK_GOOD.PROPERTY_ARTNUMBER
```

#### Сложный вариант
- Если поля не попадают в список доступных для получения GetList
- Старые версии Bitrix Framework
- Необходимость модификации данных

<details> 
<summary>  Модификация через result_modifier.php </summary> 

```php
$arArtNumberID = [];
// Собираем ID's необходимых привязанных свойств
// Будем использовать при фильтрации
foreach($arResult["ITEMS"] as $Item){
    $arArtNumberID[] = $Item["PROPERTIES"]["LINK_GOOD"]["VALUE"];
}

// Запрос
$arOrder = false;
$arFilter = array(
    "IBLOCK_ID" => 2,
    "ACTIVE" => "Y",
    "ID" => $arArtNumberID
);
$arGroupBy = false;
$arNavStartParams = array("nTopCount" => 50);
$arSelect = array("ID", "NAME", "PROPERTY_ARTNUMBER");

$dbResult = CIBlockElement::GetList(
    $arOrder,
    $arFilter,
    $arGroupBy,
    $arNavStartParams,
    $arSelect
);

$arResult["GOOD_ELEM"] = array();
while($arRes = $dbResult->GetNext()){
    $arResult["GOOD_ELEM"][$arRes["ID"]] = $arRes;
}
pre($arResult["GOOD_ELEM"]);
```

</details>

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