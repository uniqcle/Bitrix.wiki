## D7

```
\Bitrix\Iblock\ElementTable::getList()              // элементы инфоблока
\Bitrix\Iblock\TypeTable::getList();                // типы инфоблоков
\Bitrix\Iblock\IblockTable::getList();              // инфоблоки
\Bitrix\Iblock\PropertyTable::getList();            // свойства инфоблоков
\Bitrix\Iblock\PropertyEnumerationTable::getList(); // значения свойств, например списков
\Bitrix\Iblock\SectionTable::getList();             // Разделы инфоблоков
\Bitrix\Iblock\InheritedPropertyTable::getList();   // Наследуемые свойства (seo шаблоны)
```

```ElementTable``` - класс для работы с таблицей элементов инфоблоков.

```https://dev.1c-bitrix.ru/api_d7/bitrix/iblock/elementtable/index.php```


### ```getList```

> Iblock Table ```\Bitrix\Iblock\ElementTable::GetList(array());```

<details> 
<summary> Выборка инфоблоков </summary> 

```php
$result = \Bitrix\Iblock\ElementTable::GetList(array(
    'select' => array('NAME'),
    'filter' => array('ID' => 1)
));
while($row = $result->fetch() ){
    pre($row);
}
```
</details> 
