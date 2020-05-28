## Buffering
<details> 
<summary>  Буферизация в PHP </summary> 

Простой вариант

```php
ob_start(); 
//Запись в буффер
echo '777'; 
//Получение из буффера
$content = ob_get_contents(); 
//Очистили буффер
ob_clean(); 

echo '2222';
//Вывод из буффера
echo $content; 
```
Буферизация. Простой вариант с очисткой буффера
```php
ob_start(); 
//Запись в буффер
echo '777'; 
//Запись в переменную и сразу очистка буффера
$content = ob_get_clean();

echo '2222';

echo $content; 
```
</details>

<details> 
<summary>  Буферизация в Битриксе </summary> 

```php 
ob_start(); 
//Запись в буффер
echo '777'; 

$content = ob_get_clean();
//Запись в переменную
$APPLICATION->AddViewContent('seven_variable', $content);

echo '111'; 
//Вывод переменной буфера
echo $APPLICATION->ShowViewContent('seven_variable'); 
```

Буфферизация в Битрикс. 2 вариант. 
```php
//Помещяем в буффер
$this->SetViewTarget('TESTED');
echo '1111'; 
$this->EndViewTarget();

echo '2222'; 

//Вызов из буффера
$APPLICATION->ShowViewContent('TESTED'); 
```

</details>

## Событие OnEndBufferContent

Вызывается при выводе буферизированного контента. Код можно размещать как init.php так и в component_epilog.php

```php
AddEventHandler("main", "OnEndBufferContent", array("MyHandlers", "OnEndBufferContentHandler"));

class MyHandlers
{
    ...
    function OnEndBufferContentHandler(&$content){
        $content = str_replace("Тренды сезона", "Интернет магазин", $content);
    }
}
```

D7

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler("main", "OnEndBufferContent", "OnEndBufferContentHandler");

function OnEndBufferContentHandler (&$content) {
    $content = str_replace("Тренды сезона", "Интернет магазин D7", $content);
}
```

## Отложенные функции. AddBufferContent

## Examples
* [Как узнать что находимся в карточке товара компонента ](https://toster.ru/q/527797)
