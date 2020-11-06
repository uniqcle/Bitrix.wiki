## D7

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
