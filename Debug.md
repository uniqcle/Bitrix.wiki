<details> 
<summary> Renewal Demo </summary> 

### 1. Способ.

не советую его делать на сайте который будет со временем переведен на Боевую лицензию, так как не проверял - сработает ли потом переход.

Открываем файл по пути: ```/bitrix/modules/main/include.php```

Для начала рекомендую сделать копию файла!

Найти в нем:  ```$GLOBALS[___594810041(121)]= OLDSITEEXPIREDATE;``` (нажимаете поиск, введите ```OLDSITEEXPIREDATE``` и перед ним должен быть знак равно ( ```=``` ).

Возможно есть и другие варианты, но ключевой момент это ( ```=``` ) перед «```OLDSITEEXPIREDATE```»,

Заменяем ```OLDSITEEXPIREDATE``` на следующее: ```time()+86400*1```, где ```1``` — это количество дней которое осталось до конца пробного периода от настоящего времени.

В итоге кусок кода должен выглядеть вот так: ```$GLOBALS[___594810041(105)]= time()+86400*1```;

Жмем Сохранить!)


### 2. Способ.

Его можно применить к сайтам которые в дальнейшем будут переведены на боевую лицензию 1С-Битрикс.

За контроль демо версии 1С-Битрикс отвечают хэшированные значения дат в базе данных и в одном из файлов.

И так начнем:

1. Ставим на локальный ПК или на хостинг аналогичную новую демо версию битрикс.
2. Вытаскиваем из нее из таблицы Базы данных ```b_option``` значение ```VALUE=>FVkQfGYUCUVcBhcECgsTAQ==```

```NAME=>admin_passwordh VALUE=>FVkQfGYUBgYtCUVcBhcECgsTAQ==```

Вытащить значение можно через админку Битрикс, перейдите по пути - ```Ваш_сайт/bitrix/admin/perfmon_tables.php?lang=ru```

Далее полученное значение VALUE ставим в действующий битрикс.

3. Далее открываем файл ```define.php``` по пути ```/bitrix/modules/main/admin/define.php```
и копируем из него ```define("TEMPORARY_CACHE", "ARtsfwb2MMdgebRtkG2sA");```
и вставляем в аналогичный файл на своем сайте.

4. Очищаем папку ```/bitrix/managed_cache/```

</details>

<details> 
<summary> Core Removing </summary> 

- Архивируем папку битрикс, 

- переносим на локалку, 

- удаляем ```backup```, ```cache```, ```managed_cache```, ```stack_cache```, ```wizards```.

Далее оставшиеся части скармливаем PhpStorm. Создаем папку где-нибудь ```core_bitrix``` (как внешняя библиотека). 

```External Libraries```->```Configure PHP Include Path```->```+```
 

</details>

## GitHub
* [https://github.com/studiofact/wiki-bitrix/wiki](https://github.com/studiofact/wiki-bitrix/wiki)
* [https://github.com/sidigi/bitrix-info/wiki](https://github.com/sidigi/bitrix-info/wiki)
* [https://github.com/awesomebitrix/awesome-bitrix](https://github.com/awesomebitrix/awesome-bitrix)

## Useful Functions

* [CMain Functions](https://dev.1c-bitrix.ru/api_help/main/functions/index.php)

<details> 
<summary> Работа с объектами  </summary> 

```php
//Преобразует объект в массив
function xml2array($xmlObject, $out = []){
    foreach( (array)$xmlObject as $index => $node){
        $out[$index] = (is_object($node)) ? xml2array($node) : $node;
    }
    return $out;
}
```

</details>

<details> 
<summary> Date/Time  </summary> 

```php
//Время в формате сайта
ConvertTimeStamp(false,"FULL");

// Преобразует в опредленный формат
...
while ($arItem = $rs->Fetch()) {
            $arItem['MYTIME'] = FormatDateFromDB($arItem["DATE_ACTIVE_FROM"], 'DD.MM.y');
            $this->arResult['ITEMS'][] = $arItem;
}
```

* [Работа с датой и временем D7](https://mrcappuccino.ru/blog/post/d7-work-with-datetime)
* [Функции для работы с датами, временем и календарем](https://dev.1c-bitrix.ru/api_help/main/functions/date/index.php)
* [Класс для работы с датами](https://dev.1c-bitrix.ru/api_d7/bitrix/main/type/date/index.php)
* [Класс для работы с датами и временем](https://dev.1c-bitrix.ru/api_d7/bitrix/main/type/datetime/index.php)

</details>

<details> 
<summary> Debug Settings </summary> 

```.settings.php```

```php
  'exception_handling' => array (
    'value' => array (
      'debug' => false,
      'handled_errors_types' => E_ALL & ~E_NOTICE & ~E_STRICT & ~E_USER_NOTICE,
      'exception_errors_types' => E_ALL & ~E_NOTICE & ~E_WARNING & ~E_STRICT & ~E_USER_WARNING & ~E_USER_NOTICE & ~E_COMPILE_WARNING & ~E_DEPRECATED,
      'ignore_silence' => false,
      'assertion_throws_exception' => true,
      'assertion_error_type' => 256,
      'log' => array (
        'settings' => array (
          'file' => 'bitrix/modules/error.log',
          'log_size' => 1000000,
        ),
      ),
    ),
    'readonly' => false,
  ),
```

Подробнее ```https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=43&LESSON_ID=2795```

</details>

<details> 
<summary> Debug Functions </summary> 

```php
// Запись отладочной информации в файл
Bitrix\Main\Diag\Debug::writeToFile(array('ID' => $id, 'fields'=>$fields ),"","/bitrix/tmp/logname.log");
Bitrix\Main\Diag\Debug::dumpToFile(array('ID' => $id, 'fields'=>$fields ),"","/bitrix/tmp/logname.log");

// Время исполнения скрипта
// В начале исследуемого участка кода, добавляем: 
Bitrix\Main\Diag\Debug::startTimeLabel('test');
// в конец: 
Bitrix\Main\Diag\Debug::endTimeLabel('test'); 
// И для вывода используем: 
Bitrix\Main\Diag\Debug::getTimeLabels(); 

// Получение текущей метки времени
Bitrix\Main\Diag\Helper::getCurrentMicrotime(); 

// Получение стека вызова функций
Bitrix\Main\Diag\Helper::getBackTrace($limit = 0, $options = null);

// Вывод для админа
global $USER;
if ($USER->IsAdmin()){
    debug($arResult['ITEMS']);
}  
 

file_put_contents($_SERVER["DOCUMENT_ROOT"]."/UserFields.log", var_export($arEl, true)."\n\r", FILE_APPEND | LOCK_EX);
file_put_contents($_SERVER["DOCUMENT_ROOT"]."/StatusEXTERNAL.log", var_export($UserXml, true)."\n\r", FILE_APPEND | LOCK_EX);

$begin = microtime(true);
// какой-то код, который по вашему времени может выполняться долго
echo microtime(true) - $begin;

```

</details>

## ```\Exception```

Все исключения D7 наследуются от встроенного в PHP класса ```\Exception```, который присутствует в PHP начиная с версии 5.1. 

У данного класса есть не переопределяемые методы ```getMessage()```, ```getCode()```, ```getFile()```, ```getLine()```, ```getTrace()```, ```getTraceAsString()```, а так же переопределяемый метод ```__toString()```.

<details> 
<summary> Готовые классы исключений Bitrix Framework </summary> 

```
\Exception
 Bitrix\Main\SystemException - базовый класс всех системных исключений
    \Bitrix\Main\IO\IoException - базовый класс всех исключений файлового ввода-вывода
      \Bitrix\Main\IO\FileDeleteException - исключение при удалении файла
      \Bitrix\Main\IO\FileNotFoundException - отсутствие требуемого файла
      \Bitrix\Main\IO\FileOpenException - исключение при открытии файла
      \Bitrix\Main\IO\InvalidPathException - не корректный путь
      \Bitrix\Main\IO\FileNotOpenedException - файл не открыт
    \Bitrix\Main\Config\ConfigurationException - ошибка в конфигурации
    Bitrix\Main\Security\SecurityException - ошибка безопасности
      \Bitrix\Main\Security\Sign\BadSignatureException - исключения ошибок подписи.
    \Bitrix\Main\ArgumentException - базовый класс исключений, связанных с входящими параметрами методов
      \Bitrix\Main\ArgumentNullException - параметр должен быть не пустым
      \Bitrix\Main\ArgumentOutOfRangeException - параметр вне допустимого диапазона
      \Bitrix\Main\ArgumentTypeException - параметр не допустимого типа
    \Bitrix\Main\DB\Exception - базовый класс для исключений БД
      \Bitrix\Main\DB\ConnectionException - исключение при соединении
      \Bitrix\Main\DB\SqlException - исключение при выполнении запроса
    \Bitrix\Main\NotSupportedException - вызывается, если функционал не поддерживается
    \Bitrix\Main\NotImplementedException - вызывается, если функционал должен поддерживаться, но пока не реализован
 \Bitrix\Main\ObjectPropertyException - исключение выводится когда свойства объекта не валидны.
 \Bitrix\Main\ObjectNotFoundException - выводит исключение когда объект не существует.
 \Bitrix\Main\ObjectException - исключение выводится, если объект не может быть создан.
 \Bitrix\Main\LoaderException - исключение в загрузчике
```

</details>

Настройка обработки исключений производится в файле

<details> 
<summary> .setting.php </summary> 

```php
...
  'exception_handling' => 
  array (
    'value' => 
    array (
      'debug' => true,
      'handled_errors_types' => 4437,
      'exception_errors_types' => 4437,
      'ignore_silence' => false,
      'assertion_throws_exception' => true,
      'assertion_error_type' => 256,
      'log' => NULL,
    ),
    'readonly' => false,
  ),
```

</details>

## Exceptions in Modules/Components

```php
...
$path=$this->GetPath()."/install/components";

if(\Bitrix\Main\IO\Directory::isDirectoryExists($path))
  CopyDirFiles($path, $_SERVER["DOCUMENT_ROOT"]."/bitrix/components", true, true);
else
  throw new \Bitrix\Main\IO\InvalidPathException($path);
```

<details> 
<summary> Own Exceptions </summary> 

```local/modules/uniqcle.d7/lib/divisionerror.php```

```php
namespace Uniqcle\D7;

class DivisionError extends \Bitrix\Main\SystemException {
    protected $param1;
    protected $param2;

    public function __construct($type = 'division by zero', $param1 = 0, $param2 = 0, \Exception $prev = null)
    {
        $message = 'An error has occured: '. $type;
        $this->param1 = $param1;
        $this->param2 = $param2;

        parent::__construct($message, false, false, false, $prev);
    }

    public function getParam1(){
        return $this->param1;
    }

    public function getParam2(){
        return $this->param2;
    }
}
```

```local/modules/uniqcle.d7/lib/division.php```

```php
namespace Uniqcle\D7;

class Division{
    public static function divided($param1 = 0, $param2 = 0){
        if($param2 === 0)
            throw new \Uniqcle\D7\DivisionError('Деление на ноль', $param1, $param2);

        return $param1/$param2;
    }
}
```

```local/modules/uniqcle.d7/install/components/uniqcle/d7.exception/division.php```

```php
use \Bitrix\Main,
    \Bitrix\Main\Loader,
    \Bitrix\Main\Localization\Loc;
use \Uniqcle\D7\Division;

class D7Exception extends CBitrixComponent
{
    protected function checkModules(){
        if(!Loader::includeModule('uniqcle.d7'))
            throw new \Bitrix\Main\LoaderException(Loc::getMessage('UNIQCLE_D7_MODULE_NOT_INSTALLED'));
    }

    public function var1(){
        // return Division::divided(4,2);
        return Division::divided(4,0);
    }

    public function executeComponent(){
        try{
            $this->includeComponentLang('class');

            $this->checkModules();

            $this->arResult = $this->var1();

            $this->includeComponentTemplate();

        } catch(\Uniqcle\D7\DivisionError $e) {

            ShowError($e -> getMessage());

            var_dump($e -> getParam1());

            var_dump($e -> getParam2());
        }
    }
}
```

</details>

## Courses

<details> 
<summary> List </summary> 

* [Академия 1С-Битрикс](https://academy.1c-bitrix.ru/training/course/)
* [WebForMySelf](https://webformyself.com/bitrix/)
* [КурсДремина](https://www.youtube.com/watch?v=JioES6mkKQU&list=PLKwWIWQrJ6ZoJ2mu2vJxrssHjDqOmp06_)
* [КурсБазарова](https://camouf.ru/video/new_store/)
* [Битриксоид из Колхоза](https://www.youtube.com/watch?v=C5NPAUapwuU&list=PLy4Hf2Vh5ftbtGha_zNMVkgikeJRwOyqS&index=1)
* [КурсАлександраЛырмина](https://www.youtube.com/watch?v=eh6anywHL-U&index=1&list=PLoFURCeom_FW69pa7TQNpMsBE2s2gdu-y)
* [TechVideo](http://www.teachvideo.ru/course/130)
* [ДенисГорелов](https://www.youtube.com/watch?v=xfBk3DTgheI&list=PL8pp2EAvIK-JoNuEQUoBYgVp6DgMV9Ni2)
* [ДмитрийАкифьев](https://www.youtube.com/user/akifjevda/videos)
* [KatrinaNeva](https://www.youtube.com/watch?v=RrfOj3XXIrU&list=PLL7XEpvijjxji2NgdC-ZyUhuJJRvpa3Nz)
* [Dimos](https://www.youtube.com/watch?v=rPUb-thW3eA&list=PLloc5hlT7wzyBwD_YeWFyrG7KDhS5kE4U)
* [Открытая школа разработчиков 1С-Битрикс](https://www.youtube.com/watch?v=UPgTFZCulLQ&index=1&list=PLJBMJxtVVkSHE7TMEPQ35GFnA5nxHJaUa)
* [Кастомизация Админки](https://www.youtube.com/watch?v=75qvKTSk0zU&list=PLqK-fUrCUss1un5pqM3aRxIp4O5y0A5gA)

</details>