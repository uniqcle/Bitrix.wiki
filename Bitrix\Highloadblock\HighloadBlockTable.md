```php
<?php require($_SERVER["DOCUMENT_ROOT"]. '/bitrix/modules/main/include/prolog_before.php');

use Bitrix\Main\Loader;

Loader::includeModule('highloadblock'); 

$arHLBlock = Bitrix\Highloadblock\HighloadBlockTable::getById(9)->fetch();
$obEntity = Bitrix\Highloadblock\HighloadBlockTable::compileEntity($arHLBlock);
$strEntityDataClass = $obEntity->getDataClass();

$urlRoot = __DIR__ . '/data/data.xml';

$xmlObject = simplexml_load_file($urlRoot);


foreach($xmlObject as $item){

    $rsData = $strEntityDataClass::getList(array(
        "select" => array('UF_NAME', 'UF_DESCRIPTION'),
        "filter" => [],
        "order" => []
    ));

    //1 вар.
    if ($data = $rsData->Fetch());
    else {
        //ветка, когда элемент не найден
        foreach ($item->VIKRASKA->children() as $vikraska) {

            // Массив полей для добавления
            $data = array(
                "UF_NAME" => $vikraska->attributes(),
                "UF_DESCRIPTION" => $vikraska
            );

            $result = $strEntityDataClass::add($data);

            echo "Элемент добавлен </br>";

        }
    }
}
```
```php
use Bitrix\Highloadblock as HL;

use Bitrix\Main\Entity;
$hlblock = HL\HighloadBlockTable::getById(1)->fetch();
$entity = HL\HighloadBlockTable::compileEntity($hlblock);
$main_query = new Entity\Query($entity);
$main_query->setSelect(array('*'));
$main_query->setFilter(array('UF_XML_ID' => $colors));
$result = $main_query->exec();
$result = new CDBResult($result);

while ($row = $result->Fetch()) {
    $t[$row['UF_XML_ID']] = $row;
}
foreach ($arResult['COLORS'] as $k => &$value) {
    $value['COLOR_FILE'] = CFile::GetPath($t[$value['PROPERTY_COLOR_REF2_VALUE']]['UF_FILE']);
}
unset($value);
```

### Source
[API D7 работа с Highload блокам в Битрикс](https://devforces.ru/blog/api-d7-rabota-s-highload-blokam-v-bitriks/)