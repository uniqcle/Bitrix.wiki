* [Entity Intro]()
* [Operations]()

## Entity Intro

> ```Сущность``` - совокупность коллекции объектов, с присущей базовой низкоуровневой логикой. 1 сущность описывает одну таблицу в БД и связь с другими сущностями. 

<details> 
<summary> Type's Fields </summary> 

```php
DataField       // Дата
 DatetimeField  // Дата и время
BooleanField    // true/false
IntegerField    // Целое число
FloatField      // Число
EnumField	// Значение из списка
StringField     // Строка
 TextField      // Текст
```

</details> 

<details> 
<summary> 1. Creating Entity Class (BookTable) </summary> 

> ```local/modules/uniqcle.d7/lib/book.php```

```php
namespace Uniqcle\D7;

use \Bitrix\Main\Entity;
use \Bitrix\Main\Type;

class BookTable extends Entity\DataManager
{
    public static function getTableName(){
        return 'b_uniqcle_d7_book';
    }

    // Возвращает имя подключения к БД
    /*public static function getConnectionName(){
        return 'default';
    }*/

    public static function getMap(){
        return array(
            //ID
            new Entity\IntegerField('ID', array(
                'primary' => true,
                'autocomplete' => true
            )),
            // Название
            new Entity\StringField('NAME', array(
                'required' => true
            )),
            // Год выхода
            new Entity\IntegerField('RELEASED', array(
                'required' => true
            )),
            // ISBN
            new Entity\StringField('ISBN', array(
                'required' => true,
                'column_name' => 'ISBNCODE'
            )),
            // ФИО Автора
            new Entity\StringField('AUTHOR'),
            // Дата и время поступления книги в магазин
            new Entity\DatetimeField('TIME_ARRIVAL'),
            // Описание книги
            new Entity\TextField('DESCRIPTION'),
            // Сколько лет книги
            new Entity\ExpressionField('AGE_YEAR',
                'YEAR(CURDATE())-%s', array('RELEASED')
            )
        );
    }
}
```


</details>

<details> 
<summary> 2. Creating DB Table/ Drop Table </summary> 

> ```local/modules/uniqcle.d7/install/index.php```

```php
...
    function InstallDB($install_wizard = true){
        Loader::includeModule($this->MODULE_ID);

        //Проверяем существует ли таблица в БД
        if(!Application::getConnection()->                                     // В качестве параметра может быть \Academy\D7\BookTable::getConnectionName()
            isTableExists( Base::getInstance('\Uniqcle\D7\BookTable')->getDBTableName() )){

            Base::getInstance('\Uniqcle\D7\BookTable')->createDbTable(); // При описании ORM-сущности, создает таблицу в БД
            }
    }

    function UnInstallDB($arParams = Array()){

        Loader::includeModule($this->MODULE_ID);

        Application::getConnection()->   // В качестве параметра \Academy\D7\BookTable::getConnectionName()
        queryExecute('drop table if exists '.Base::getInstance('\Uniqcle\D7\BookTable')->getDBTableName());

        Option::delete($this->MODULE_ID);
    }
...
```

</details>

## Operations

#### ```\Uniqcle\D7\BookTable::add()```

```php
function var1()
    {
        $result = BookTable::add(array(
            'NAME' => 'Название книги',
            'RELEASED' => '2020',
            'ISBN' => '978-0321127426',
            'AUTHOR' => 'ФИО',
            'TIME_ARRIVAL' => new Type\DateTime('04.09.2015 00:00:00'),
            'DESCRIPTION' => 'Описание книги'
        ));

        return $result;
    }
```


### ```getList```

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

### ```delete```
```$result = \My\Module\MyTable::delete($id);```

```php
\Bitrix\Main\GroupTable::delete([
    "ID" => 10
]);
```

### Creating Entity
```https://academy.1c-bitrix.ru/education/?COURSE_ID=85&LESSON_ID=7278&LESSON_PATH=7252.7278```

### DOC
```https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=43&LESSON_ID=4803&LESSON_PATH=3913.3516.5748.4803```

```https://github.com/SidiGi/bitrix-info/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D0%B0%D1%8F-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-ORM```

