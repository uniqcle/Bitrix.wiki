<details> 
<summary> GROUPS </summary> 

</details>

## Structure Complex Component
```local-components-uniqcle```
```
complex.component
  lang
    ru
      .description.php
      .parameters.php
  templates
    .default     
      result-modifier.php
      template.php
  .description.php
  .parameters.php
  component.php
```
## ```.parameters.php```
для настройка простых компонентов и ЧПУ. В файле формируется массив ```$arComponentParameters```, который состоит из двух ключей: ```GROUPS``` и ```PARAMETERS```.
 
В ```GROUPS``` задаются массивы, описывающие разделы (группы) настроек. 
```php
$arComponentParameters = array(
    "GROUPS" => array(
        "LIST"    =>  array(
            "NAME"  =>  "Мои личные списки",
            "SORT"  =>  "300",
        ),
    ),
    "PARAMETERS" => array(
    ...
```

<details> 
<summary> Ключ GROUPS </summary> 

По умолчанию, в любом компоненте присутствуют следующие группы:
* ```ADDITIONAL_SETTINGS``` - появляется при указании SET_TITLE;
* ```CACHE_SETTINGS``` - настройки кэша, появляется при указании CACHE_TIME;
* ```SEF_MODE``` - настройки ЧПУ;
* ```URL_TEMPLATES``` - шаблоны ссылок;
* ```VISUAL``` - настройки внешнего вида;
* ```DATA_SOURCE``` - источник данных, ID и TYPE инфоблока;
* ```BASE``` - основные параметры;
* ```AJAX_SETTINGS``` - настройки AJAX.

</details>

Значением ключа ```PARAMETERS``` является массив параметров компонента.  

```php
"код параметра" => array(
    "PARENT" => "код группы",  // если пустое - ставится ADDITIONAL_SETTINGS
    "NAME" => " название параметра на текущем языке", //рекомендуется подключение из lang файлов с помощью GetMessage(),
    "TYPE" => "тип элемента управления, в котором будет устанавливаться параметр",
    "REFRESH" => "перегружать настройки или нет после выбора (N/Y)",
    "MULTIPLE" => "одиночное/множественное значение (N/Y)",
    "VALUES" => "массив значений для списка ('TYPE' = 'LIST')",
    "ADDITIONAL_VALUES" => "показывать поле для значений, вводимых вручную (Y/N)",
    "SIZE" => "число строк для списка (если нужен не выпадающий список)",
    "DEFAULT" => "значение по умолчанию",
    "COLS" => "ширина поля в символах",
),
```

<details> 
<summary> Ключ TYPE </summary> 

Ключ TYPE может принимать одно из следующих значений:

* ```LIST``` для списка
* ```STRING``` для поля ввода
* ```CHECKBOX``` для чекбокса
* ```CUSTOM``` для своих элементов управления

</details>

В некоторых случаях требуется заполнять списки значениями из инфоблоков, в этом случае можно использовать средства API и формировать массивы для ```VALUES``` до определения массива ```$arComponentParameters```. В следующем примере для параметров ```IBLOCK_TYPE``` и ```IBLOCK_ID``` формируются массивы ```$paramIBlockTypes``` и ```$paramIBlocks``` соответственно.

<details> 
<summary> Заполнение списка значениями из ИБ </summary> 

```php
if (!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true) die();

if (!CModule::IncludeModule("iblock"))
{
    ShowMessage(GetMessage("IBLOCK_ERROR"));
    return false;
}
// Получение списка типов инфоблоков
$dbIBlockTypes = CIBlockType::GetList(array("SORT"=>"ASC"), array("ACTIVE"=>"Y"));
while ($arIBlockTypes = $dbIBlockTypes->GetNext())
{
    $paramIBlockTypes[$arIBlockTypes["ID"]] = $arIBlockTypes["ID"];
}

// Получение списка инфоблоков заданного типа
$dbIBlocks = CIBlock::GetList(
    array(
        "SORT"  =>  "ASC"
    ),
    array(
        "ACTIVE"    =>  "Y",
        "TYPE"      =>  $arCurrentValues["IBLOCK_TYPE"],
    ));
while ($arIBlocks = $dbIBlocks->GetNext())
{
    $paramIBlocks[$arIBlocks["ID"]] = "[" . $arIBlocks["ID"] . "] " . $arIBlocks["NAME"];
}

// Формирование массива параметров
$arComponentParameters = array(
    "GROUPS" => array(
    ),
    "PARAMETERS" => array(
        "IBLOCK_TYPE"   =>  array(
            "PARENT"    =>  "BASE",
            "NAME"      =>  GetMessage("IBLOCK_TYPE"),
            "TYPE"      =>  "LIST",
            "VALUES"    =>  $paramIBlockTypes,
            "REFRESH"   =>  "Y",
            "MULTIPLE"  =>  "N",
        ),
        "IBLOCK_ID" =>  array(
            "PARENT"    =>  "BASE",
            "NAME"      =>  GetMessage("IBLOCK_ID"),
            "TYPE"      =>  "LIST",
            "VALUES"    =>  $paramIBlocks,
            "REFRESH"   =>  "Y",
            "MULTIPLE"  =>  "N",
        ),
    ),
);
```

</details>
