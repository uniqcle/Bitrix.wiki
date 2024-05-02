### Выборка ```getList```

```php
use Bitrix\Main\Loader;
use Bitrix\Highloadblock as HL;

Loader::includeModule("highloadblock");

// Получение id highload-блока
$dbHL = HL\HighloadBlockTable::getList(['filter' => ['NAME' => 'MusicAlbum']]);
if ($arItem = $dbHL->Fetch()) {
	//ID highloadblock блока, к которому будет делать запросы.
	$hlBlockId = $arItem['ID'];
}

// initialize
//определяем объект hl-блока, наша таблица hl блока
$hlBlockObject = HL\HighloadBlockTable::getById($hlBlockId)->fetch();
//сгенерируме сущность hl, которая позволит использовать класс для работы с hl
$entity = HL\HighloadBlockTable::compileEntity($hlBlockObject);
//получаем название класса (в строковом виде)  для работы с hl
$strEntityDataClass = $entity->getDataClass();

//work
// получаем название таблицы
$entityTableName = $strEntityDataClass::getTableName();
debug($entityTableName);

// Выборка данных
$rsData = $strEntityDataClass::getList(array(
	"select" => array("*"),
	"order" => array("ID" => "ASC"),
	//"filter" => array("UF_TITLE"=>'A Historic Love',)  // Задаем параметры фильтра выборки
	"filter" => array("ID"=> [5, 1],)
));
$arItems = [];
while($arItem = $rsData->fetch()){
	$arItems[] = $arItem;
}

debug($arItems);
```

### Выборка через ```new Query($entity)```

```php
use Bitrix\Main\Loader;
use Bitrix\Highloadblock as HL;
use Bitrix\Main\Entity\Query;

Loader::includeModule("highloadblock");

// Получение id highload-блока
$dbHL = HL\HighloadBlockTable::getList(['filter' => ['NAME' => 'MusicAlbum']]);
if ($arItem = $dbHL->Fetch()) {
	//ID highloadblock блока, к которому будет делать запросы.
	$hlBlockId = $arItem['ID'];
}

// initialize
//определяем объект hl-блока, наша таблица hl блока
$hlBlockObject = HL\HighloadBlockTable::getById($hlBlockId)->fetch();
//сгенерируме сущность hl, которая позволит использовать класс для работы с hl
$entity = HL\HighloadBlockTable::compileEntity($hlBlockObject);

$arRandItems = [];
$arFilter = [];

$q = new Query($entity);
$q->setSelect(array('*'));
$q->setFilter($arFilter);
$q->setLimit(5);
$q->registerRuntimeField(
	'RAND', array('data_type' => 'float', 'expression' => array('RAND()'))
);
$q->addOrder("RAND", "ASC");
$result = $q->exec();

while ($arItem = $result->Fetch()) {
	$arRandItems[] = $arItem;
}

debug($arRandItems);
```

### Добавление ```$strEntityDataClass::add($arElementFields)```

```php
use Bitrix\Main\Loader;
use Bitrix\Highloadblock as HL;

Loader::includeModule("highloadblock");

// Получение id highload-блока
$dbHL = HL\HighloadBlockTable::getList(['filter' => ['NAME' => 'MusicAlbum']]);
if ($arItem = $dbHL->Fetch()) {
	//ID highloadblock блока, к которому будет делать запросы.
	$hlBlockId = $arItem['ID'];
}

// initialize
//определяем объект hl-блока, наша таблица hl блока
$hlBlockObject = HL\HighloadBlockTable::getById($hlBlockId)->fetch();
//сгенерируме сущность hl, которая позволит использовать класс для работы с hl
$entity = HL\HighloadBlockTable::compileEntity($hlBlockObject);
//получаем название класса (в строковом виде)  для работы с hl
$strEntityDataClass = $entity->getDataClass();

//add
$arElementFields = array(
        'UF_AUTHOR' => [1],
        'UF_TITLE' => 'lorem ipsum',
        'UF_YEAR' => 2024
);

$objResult = $strEntityDataClass::add($arElementFields);
$ID = $objResult->getID();
$bSuccess = $objResult -> isSuccess();

if($bSuccess){
	echo "HighloadBlock Element {$ID} added!";
} else {
	$arErrors = $objResult->getErrorMessages();
	foreach($arErrors as $err):
		echo "Error " . $err . "<br>";
	endforeach;
}
```

### Обновление ```$strEntityDataClass::update($arItem['ID'], ['UF_YEAR' => 2025])```

```php
use Bitrix\Main\Loader;
use Bitrix\Highloadblock as HL;

Loader::includeModule("highloadblock");

// Получение id highload-блока
$dbHL = HL\HighloadBlockTable::getList(['filter' => ['NAME' => 'MusicAlbum']]);
if ($arItem = $dbHL->Fetch()) {
	//ID highloadblock блока, к которому будет делать запросы.
	$hlBlockId = $arItem['ID'];
}

// initialize
//определяем объект hl-блока, наша таблица hl блока
$hlBlockObject = HL\HighloadBlockTable::getById($hlBlockId)->fetch();
//сгенерируме сущность hl, которая позволит использовать класс для работы с hl
$entity = HL\HighloadBlockTable::compileEntity($hlBlockObject);
//получаем название класса (в строковом виде)  для работы с hl
$strEntityDataClass = $entity->getDataClass();

//update
$arItem['ID'] = 5;
$objResult = $strEntityDataClass::update($arItem['ID'], ['UF_YEAR' => 2025]);

$ID = $objResult->getID();
$bSuccess = $objResult -> isSuccess();

if($bSuccess){
	echo "HighloadBlock Element {$ID} was updated!";
} else {
	$arErrors = $objResult->getErrorMessages();
	foreach($arErrors as $err):
		echo "Error " . $err . "<br>";
	endforeach;
}
```

### Удаление ```$strEntityDataClass::delete($arItem['ID'])```

```php
use Bitrix\Main\Loader;
use Bitrix\Highloadblock as HL;

Loader::includeModule("highloadblock");

// Получение id highload-блока
$dbHL = HL\HighloadBlockTable::getList(['filter' => ['NAME' => 'MusicAlbum']]);
if ($arItem = $dbHL->Fetch()) {
	//ID highloadblock блока, к которому будет делать запросы.
	$hlBlockId = $arItem['ID'];
}

// initialize
//определяем объект hl-блока, наша таблица hl блока
$hlBlockObject = HL\HighloadBlockTable::getById($hlBlockId)->fetch();
//сгенерируме сущность hl, которая позволит использовать класс для работы с hl
$entity = HL\HighloadBlockTable::compileEntity($hlBlockObject);
//получаем название класса (в строковом виде)  для работы с hl
$strEntityDataClass = $entity->getDataClass();

//delete
$arItem['ID'] = 6;
$objResult = $strEntityDataClass::delete($arItem['ID']);

//$ID = $objResult->getID();
$bSuccess = $objResult -> isSuccess();

if($bSuccess){
	echo "HighloadBlock Element was deleted!";
} else {
	$arErrors = $objResult->getErrorMessages();
	foreach($arErrors as $err):
		echo "Error " . $err . "<br>";
	endforeach;
}
```


<details>
<summary> выборка, добавление </summary> 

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

</details> 

<details> 
<summary> выборка query </summary> 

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

</details>
