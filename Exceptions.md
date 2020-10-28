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

</details>