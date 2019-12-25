```php
use Bitrix\Main\Application,
    Bitrix\Main\Web\Uri;

$request = Application::getInstance()->getContext()->getRequest();
$uriString = $request->getRequestUri();

$uri = new Uri($uriString);                    // Получаем объект

$uri->deleteParams(array("SORT_BY"));          // Удаляем параметр
$uri->addParams(array("TESTING" => "111"));    // Добавляем параметр

$redirect = $uri->getUri();                   //Результирующую ссылку

 

// Аналог. TESTING - удаляет, SORT_BY - удаляет
echo $APPLICATION->GetCurPageParam("TESTING=123", array("SORT_BY"));
```