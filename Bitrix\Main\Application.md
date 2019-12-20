```php
use Bitrix\Main\Application, 
    Bitrix\Main\Context, 
    Bitrix\Main\Request, 
    Bitrix\Main\Server;
```
### Bitrix\Main\Application
```php
$application = \Bitrix\Main\Application::getInstance(); //Объект приложения

$docRoot = \Bitrix\Main\Application::getDocumentRoot(); //Получить document_root
$connection = \Bitrix\Main\Application::getConnection();  //соединение с БД
```
### Bitrix\Main\Context
