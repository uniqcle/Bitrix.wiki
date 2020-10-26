### ```delete```
```$result = \My\Module\MyTable::delete($id);```

```php
\Bitrix\Main\GroupTable::delete([
    "ID" => 10
]);
```

### ```GetList```

```php
BookTable::getList(array(
    'select'  => ... // имена полей, которые необходимо получить в результате
    'filter'  => ... // описание фильтра для WHERE и HAVING
    'group'   => ... // явное указание полей, по которым нужно группировать результат
    'order'   => ... // параметры сортировки
    'limit'   => ... // количество записей
    'offset'  => ... // смещение для limit
    'runtime' => ... // динамически определенные поля
));
```

> User Table ```\Bitrix\Main\GroupTable::GetList(array())```

<details> 
<summary> Выборка групп пользователей по фильтру </summary> 

```php
$result = \Bitrix\Main\GroupTable::GetList( array(
    'select' => array('NAME'),
    'filter' => array('ID' => 1)
));

while($row = $result->fetch() ){
    pre($row);
}
```

</details>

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



https://academy.1c-bitrix.ru/education/?COURSE_ID=85&LESSON_ID=7275&LESSON_PATH=7252.7275

https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=43&LESSON_ID=4803&LESSON_PATH=3913.5062.5748.4803#concept

https://github.com/sidigi/bitrix-info/wiki#orm

