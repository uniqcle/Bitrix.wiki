Возможно расширить возможности стандартного компонента
```php
result_modifier.php
component_epilog.php
.parameters.php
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
