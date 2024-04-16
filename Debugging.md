### С помощью Bitrix ```Bitrix\Main\Diag\Debug```

```php
use Bitrix\Main\Diag\Debug;

define('LOG_FILENAME', 'local/log/debug'. date("dmY"). '.log');

$arResult = [
        'URL' => 'ya.ru'
];
$debuggingInfo = date('d-m-Y'). ' отладочная информация';

// 1. в лог
Debug::writeToFile($arResult, $debuggingInfo, LOG_FILENAME);

// 2. по-умолчанию в файл /__bx_log.log
Bitrix\Main\Diag\Debug::dumpToFile($arResult, $debuggingInfo, LOG_FILENAME);

//3. По умолч. в const LOG_FILENAME
// https://dev.1c-bitrix.ru/api_help/main/functions/debug/addmessage2log.php
AddMessage2Log($arResult);

//4. На экран
Bitrix\Main\Diag\Debug::dump($arResult, $debuggingInfo);
```

### Замер скорости выполнения кода

```php
use Bitrix\Main\Diag\Debug;

Debug::startTimeLabel('SomeLabel');
$sum = 0;
for($i = 0; $i < 1000; $i++){
    $sum += $i;
}
echo $sum;

Debug::endTimeLabel('SomeLabel');

Debug::dump( Debug::getTimeLabels());
```

### Получение стека вызова функций

```php
// в init.php Отслеживает каким файлы подключаются
use Bitrix\Main\Diag\Helper;
use Bitrix\Main\Diag\Debug;

$trace = Helper::getBackTrace();
Debug::dump($trace);
```

### Отладка SQL-запросов

```php
use Bitrix\Main\Diag\Debug;

$connection = Bitrix\Main\Application::getConnection();
$tracker = $connection->startTracker();

$query1 = Bitrix\Iblock\ElementTable::getList([
        'select' => array('ID', 'NAME'),
        'filter' => array('IBLOCK_ID' => 6)
]);

$connection->stopTracker();

Debug::dumpToFile($query1->getTrackerQuery()->getSql(), "sql_dump", '/local/log/sql_dump.log');
Debug::dumpToFile($query1->getTrackerQuery()->getTime(), "sql_dump", '/local/log/sql_dump.log');

//или так. Если несколько запросов нужно отследить
foreach ($tracker->getQueries() as $query) {
	Debug::dumpToFile($query->getSql(), "sql_dump", '/local/log/sql_dump.log'); // текст запроса
	Debug::dumpToFile($query->getTrace(), "sql_dump", '/local/log/sql_dump.log'); // стек вызовов функций
	Debug::dumpToFile($query->getTime(), "sql_dump", '/local/log/sql_dump.log'); // время выполнения запроса
}
```

### debug functions

```php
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