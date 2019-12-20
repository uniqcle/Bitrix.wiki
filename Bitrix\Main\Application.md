```php
use Bitrix\Main\Application, 
    Bitrix\Main\Context, 
    Bitrix\Main\Request, 
    Bitrix\Main\Server;
```
### Bitrix\Main\Application
Приложение является базовой точкой входа (маршрутизатором) для обращения к глобальным сущностям ядра: соединение с источниками данных, управляемый кеш и т.п. Также приложение содержит глобальные данные, которые относятся к самому сайту и не зависят от конкретного хита. То есть, приложение является неизменяемой частью, не зависящей от конкретного хита.
```php
$application = \Bitrix\Main\Application::getInstance(); //Объект приложения

$docRoot = \Bitrix\Main\Application::getDocumentRoot(); //Получить document_root
$connection = \Bitrix\Main\Application::getConnection();  //соединение с БД
```
### Bitrix\Main\Context
При инициализации приложения создаётся контекст:

Контекст - это объект, отвечающий за конкретный хит. Он содержит запрос текущего хита, ответ ему, а также серверные параметры текущего хита. То есть это изменяемая часть, зависящая от текущего хита.

Чтобы получить контекст текущего хита нужно выполнить
```php
$context = Application::getInstance()->getContext();
// Или более краткая форма:
$context = Context::getCurrent();
```
Контекст содержит много полезной информации о запросе, сервере, сайте, языке.
```php
$request = $context->getRequest(); // объект Request
$server = $context->getServer();   // объект Server
$siteId = $context->getSite();     // ID текущего сайта ("s1")
$langId = $context->getLanguage(); // ID текущего языка ("ru")
```
### Bitrix\Main\Request
Объект запроса позволяет получить данные о текущем запросе: метод и протокол, запрошенный URL, переданные параметры и т.п.
```php
$request = $context->getRequest();
// Или более краткая форма:
$request = Context::getCurrent()->getRequest();
```