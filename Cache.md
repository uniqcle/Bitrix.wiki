```CBitrixComponent::SetResultCacheKeys``` - определяет ключи ```arResult```, которые будут сохранены в кеше. 

> Когда проектируем свой компонент - сохраняем в кэш только те данные, которые будем использовать в некешируемой части. 
Сохранять ITEMS с данными всех элементов явно нет смысла. 

##  Работа с component_epilog.php даже с учетом отключ. кэша  

Различие ```arResult``` между ```template``` и ```component_epilog``` в том, что в ```template``` получаем из кэша. 
В логике компонента есть метод ```$this->setResultCacheKeys```, куда попадают все свойства которые кэшируются. 
Если нам необходимо получить в ```component_epilog``` получить данные из кэша, то в ```result_modifier.php``` эти свойства необходимо закэшировать с помощью метода ```$cp->setResultCacheKeys```

```result_modifier.php```
```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();

$cp = $this->__component; // Объект компонента
// или так $cp = $this->getComponent();

// Сделаем проверку на наличие привязки к пользователю
if( $arResult['PROPERTIES']['AUTHOR']['VALUE'] ) {
    $rsUser = CUser::GetByID($arResult['PROPERTIES']['AUTHOR']['VALUE']);
    $arUser = $rsUser->Fetch();

    $arResult['AUTHOR']['NAME'] = $arUser['NAME'];
    // Кэшируем AUTHOR
    $cp->setResultCacheKeys( array("AUTHOR") );
}
// Создаем новое обрезанное название
$arResult["NAME_10"] = substr( $arResult["NAME"], 0, 10).">>>";

$cp->setResultCacheKeys( array("NAME_10") ); // Закешируем новую переменную
```

```component_epilog```
```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();
// pre($arResult);
$str = $arResult["NAME"] . ' , '. $arResult["NAME_10"];

// Создаем закешированное мета-описание
$APPLICATION->SetPageProperty("description", $str);
```
 
> Если кэшируем в классе компонента, то ```$this->setResultCacheKeys();```, согласно [доступным переменным](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=43&LESSON_ID=2499&LESSON_PATH=3913.4565.2499#cbitrixcomponent)

- ```CBitrixComponentTemplate::getComponent```(или обращение к ```$this->__component```), позволяет получить объект компонента в ```template.php```, ```result_modifier.php``` и с помощью ```SetResultCacheKeys``` доложить данные в кэш.
- ```templateData```, специальная переменная для передачи даных из ```template.php``` в ```component_epilog.php``` с поддержкой кэширования. 

> Добирать данные в ```component_epilog.php``` - не верно, он не кешируется, вы будете нагружать сервер на каждом хите. 

**Особенности**
- $arResult в ```component_epilog``` содержит меньше данных, чем в шаблоне и ```result_modifier.php```. 
- Для дополнения $arResult, доступного в ```component_epilog``` используется API ф-ия ```SetResultCacheKeys()``` в ```result_modifier.php```.
```SetResultCacheKeys()``` ограничивает ключи массива, которые передаются в кэш. 
- ```component_epilog``` подключается после исполнения шаблона, после него могут следовать вызовы API. 
- ```component_epilog``` выполняется на каждом хите, не стоит размещать в него "тяжелый код". 


https://www.directline.pro/blog/cache-bitrix/

https://www.intervolga.ru/blog/support/1c-bitrix-avtokompozit/

http://zhurov.me/blog/1c-bitrix-optimization-backend.html

https://mrcappuccino.ru/blog/post/bitrix-d7-data-cache
