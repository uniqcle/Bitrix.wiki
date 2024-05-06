## D7

```ElementTable``` - класс для работы с таблицей элементов инфоблоков.

```https://dev.1c-bitrix.ru/api_d7/bitrix/iblock/elementtable/index.php```

### ```getList```

```php
\Bitrix\Main\Loader::includeModule('iblock');

$dbItems = \Bitrix\Iblock\ElementTable::getList(array(
	'order' => array('SORT' => 'ASC'), // сортировка
	'select' => array('ID', 'NAME', 'IBLOCK_ID', 'SORT', 'TAGS'), // выбираемые поля, без свойств. Свойства можно получать на старом ядре \CIBlockElement::getProperty
	'filter' => array('IBLOCK_ID' => 4), // фильтр только по полям элемента, свойства (PROPERTY) использовать нельзя
	'group' => array('TAGS'), // группировка по полю, order должен быть пустой
	'limit' => 1000, // целое число, ограничение выбираемого кол-ва
	'offset' => 0, // целое число, указывающее номер первого столбца в результате
	'count_total' => 1, // дает возможность получить кол-во элементов через метод getCount()
	'runtime' => array(), // массив полей сущности, создающихся динамически
	'data_doubling' => false, // разрешает получение нескольких одинаковых записей
	'cache' => array( // Кеш запроса, почему-то в офф. документации об этом умалчивают
		'ttl' => 3600,
		'cache_joins' => true
	),
));

$dbItems->fetch(); // или $dbItems->fetchRaw() получение одной записи, можно перебрать в цикле while ($arItem = $dbItems->fetch())
$dbItems->fetchAll(); // получение всех записей
$dbItems->getCount(); // кол-во найденных записей без учета limit, доступно если при запросе было указано count_total = 1
$dbItems->getSelectedRowsCount(); // кол-во полученных записей с учетом limit
```

<details> 
<summary> Другие методы </summary> 

```php
add(array $data) // добавление элемента
addMulti($rows, $ignoreEvents = false)
checkFields(Result $result, $primary, array $data) // метод проверяет поля данных перед записью в БД.
delete($primary) // удаление элемента по ID
getById($id) // получение элемента по ID
getByPrimary($primary, array $parameters = array()) // метод возвращает выборку по первичному ключу сущности и по опциональным параметрам \Bitrix\Main\Entity\DataManager::getList.
getConnectionName() // метод возвращает имя соединения для сущности. 12.0.9
getCount($filter = array(), array $cache = array()) // метод выполняет COUNT запрос к сущности и возвращает результат. 12.0.10
getEntity() // метод возвращает объект сущности.
getList(array $parameters = array()) // получение элементов, подробнее было выше
getMap() // метод возвращает описание карты сущностей. 12.0.7
getRow(array $parameters) // метод возвращает один столбец (или null) по параметрам для \Bitrix\Main\Entity\DataManager::getList.
getRowById($id) // метод возвращает один столбец (или null) по первичному ключу сущности. 14.0.0
getTableName() // метод возвращает имя таблицы БД для сущности. 12.0.7
query() // метод создаёт и возвращает объект запроса для сущности.
update($primary, array $data) // обновление элемента по ID
updateMulti($primaries, $data, $ignoreEvents = false)
enableCrypto($field, $table = null, $mode = true) // метод устанавливает флаг поддержки шифрования для поля. 17.5.14
cryptoEnabled($field, $table = null) // метод возвращает true если шифрование разрешено для поля. 17.5.14
```

</details>

### D7. Получение элементов и их свойств.

```php
// D7. Получение элементов и их свойств.
$arSelect = array("ID",'IBLOCK_ID',
                  "NAME",

);
$arFilter = array(
	"IBLOCK_ID" => 22, // Автомобили
	"ACTIVE" => "Y",
);

// запрос к API D7 для получения списка элементов инфоблока
$dbItems = \Bitrix\Iblock\ElementTable::getList(array(
	'select' => $arSelect,
	'filter' =>  $arFilter,
	'order' => array("NAME" => 'DESC'),
	//'offset' => $offset,
	'limit' => 10,
	'count_total' => true,
));

// получение списка элементов
while ($arItem = $dbItems->fetch()){

	// получение всех свойств
	$dbProperty = \CIBlockElement::getProperty(
		$arItem['IBLOCK_ID'],
		$arItem['ID']
	);
	while($arProperty = $dbProperty->fetch()){
		$arItem['PROPERTIES'][] = $arProperty;
	}
	debug($arItem);

	// получение некоторых свойств свойств
	$dbProperty = \CIBlockElement::getProperty(
		$arItem['IBLOCK_ID'],
		$arItem['ID']
	);
	while($arProperty = $dbProperty->fetch()){
		$arItem["PROPERTIES"][$arProperty['CODE']] = $arProperty;
	}

	// если общая таблица элементов
	$propRes = \Bitrix\Iblock\ElementPropertyTable::getList(array(
		"select" => array("ID", "*"),
		"filter" => array("IBLOCK_ELEMENT_ID" => $arItem["ID"],),
		"order"  => array("ID" => "ASC")
	));
	while($prop = $propRes->Fetch()){
		//$arItem["PROPERTIES"][$prop["IBLOCK_PROPERTY_ID"]] = $prop;
	};
	debug($arItem);
}
```
 

<details> 
<summary> Инфоблок и его свойства </summary> 

```php
$arIblock = \Bitrix\Iblock\IblockTable::getList(array(
	'filter' => array('CODE' => 'news'),
))->fetch();

$arProps = \Bitrix\Iblock\PropertyTable::getList(array(
	'select' => array('*'),
	'filter' => array('IBLOCK_ID' => $arIblock['ID'])
))->fetchAll();
```

</details>


<details> 
<summary> Значения определенного свойства типа список </summary>

```php
$dbEnums = \Bitrix\Iblock\PropertyEnumerationTable::getList(array(
	'order' => array('SORT' => 'asc'),
	'select' => array('*'),
	'filter' => array('PROPERTY_ID' => $arIblockProp['ID'])
));
while($arEnum = $dbEnums->fetch()) {
	$arIblockProp['ENUM_LIST'][$arEnum['ID']] = $arEnum;
}
```

</details>


<details> 
<summary> Элементы инфоблока и их свойства  </summary>

```php
$dbItem = \Bitrix\Iblock\ElementTable::getList(array(
    'select' => array('ID', 'IBLOCK_ID', 'NAME'),
    'filter' => array('IBLOCK_ID' => $arIblock['ID']),
    'limit' => 100,
    'order' => array('TIMESTAMP_X' => 'ASC')
));
while ($arItem = $dbItem->fetch()) {
    $dbProperty = \CIBlockElement::getProperty($arItem['IBLOCK_ID'], $arItem['ID'], array("sort", "asc"), array('CODE' => 'LINK_ARTICLES'));
    while ($arProperty = $dbProperty->GetNext()) {
        if ($arProperty['VALUE']) {
            $arItem['LINK_ARTICLES'][] = $arProperty['VALUE'];
        }
    }
    $arItems[] = $arItem;
}
```

</details>

> В какие таблицы инфоблоков можно делать запросы

```php
\Bitrix\Iblock\TypeTable::getList(); // типы инфоблоков
\Bitrix\Iblock\IblockTable::getList(); // инфоблоки
\Bitrix\Iblock\PropertyTable::getList(); // свойства инфоблоков
\Bitrix\Iblock\PropertyEnumerationTable::getList(); // значения свойств, например списков
\Bitrix\Iblock\SectionTable::getList(); // Разделы инфоблоков
\Bitrix\Iblock\ElementTable::getList(); // Элементы инфоблоков 
\Bitrix\Iblock\InheritedPropertyTable::getList(); // Наследуемые свойства (seo шаблоны)
// и другие не особо используемые, таблицы свойств элементов нету
```

### ```CIBlockElement```
класс для работы с элементами информационных блоков.
```php
<?php
   //Подключаем модуль, чтобы пользоваться классами этого модуля
   if(CModule::IncludeModule("iblock")){

     //Перечень свойств и полей, которые необходимы в выборке
     $arSelect = ["ID", "IBLOCK_ID", "NAME", "PREVIEW_TEXT", "DETAIL_PAGE_URL", "DETAIL_PICTURE", "PROPERTY_*"];

     //Данные берем из блока 3, с активной датой
     $arFilter = ["IBLOCK_ID" => 1, "ACTIVE_DATE" => "Y", "ACTIVE"=>"Y", "!PROPERTY_SHOW_MAIN"=>false];

     //Формируем объект
     $result = CIBlockElement::GetList(
       ["DATE_ACTIVE_FROM" => "ASC", "SORT" => "DESC"], //Сортировка данных. Сначала по дате, по потом по полю SORT (по убыв)
       $arFilter, //Массив фильтр. Это те данные, которые будем фильтровать
       false, //Группировка
       ["nPageSize" => false], //Постраничная навигация. по 2эл-та на страницу
       $arSelect
     );

     //Перебираем все данные, которые попали в объект
     while($obj = $result->GetNextElement()){
       $arItem = $obj->GetFields(); //Получаем из объекта поля
       $arItem['PROPERTIES'] = $obj->GetProperties(); //Получаем свойства
       $arResult[] = $arItem;

     }
    //print_r($arResult);

   }
    ?>
```


### ```SetPropertyValues```, ```SetPropertyValuesEx```, ```SetPropertyValueCode```
http://alexvaleev.ru/iblock-prop-update/