```php
//Подключение модулей
\Bitrix\Main\Loader::includeModule('catalog');
\Bitrix\Main\Loader::includeModule('sale');

//Проверка на подключение
if(CModule::IncludeModule("form")){...}
```