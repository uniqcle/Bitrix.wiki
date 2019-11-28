### Подключение компонента
```php
<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/header.php");
$APPLICATION->SetTitle("");?>

<?
 $APPLICATION->IncludeComponent(
        "uniqcle:component.name", // разработчик:название компонента
        "",             // шаблон
        array(                    // параметры
                "CACHE_TIME" => 0,
                "CACHE_TYPE" => "A"
        )
  );
 ?>

<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/footer.php"); ?>
```
### Описание компонента
### Параметры компонента