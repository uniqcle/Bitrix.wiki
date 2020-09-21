* [Sorting](https://github.com/uniqcle/Bitrix/wiki/Sorting.-Page-Element-Count#sorting)
* [Page Element Count](https://github.com/uniqcle/Bitrix/wiki/Sorting.-Page-Element-Count#page-element-count)

### Sorting

**Логика:** При смене события на "select" идет редирект на страницу с учетом сортировки. 

На странице ```index.php```
```php

<?php
// Получаем параметр GET
$request = \Bitrix\Main\Application::getInstance()->getContext()->getRequest()->getQueryList();

$paramSort = strtoupper( $request->get('SORT_BY') ); // Получение конкретного параметра

// В зависимости от пришедших параметров устанавливаем значения для компонента
switch($paramSort){

    case 'COST_MAX_MIN':
        $sortField1 = 'catalog_PRICE_'.CONST_BASE_PRICE; //Берется из GetList
        $sortOrder1 = 'DESC';
        break;
    case 'COST_MIN_MAX':
        $sortField1 = 'catalog_PRICE_'.CONST_BASE_PRICE;
        $sortOrder1 = 'ASC';
        break;
    case 'NEW':
        $sortField1 = 'created';
        $sortOrder1 = 'DESC';
        break;
    case 'RATING':
        $sortField1 = 'property_RATING';
        $sortOrder1 = 'DESC';
        break;
    case 'NAME':       // У имени стандартая сортировка
    default:
        $sortField1 = 'name';
        $sortOrder1 = 'asc';
        $paramSort = 'NAME';
        break;
}

# Всегда одна сортировка
$sortField2 = 'id';
$sortOrder2 = 'desc';
?>

<?$APPLICATION->IncludeComponent(
	"bitrix:catalog.section",
	"skillbox_section",
        ...
        "PRICE_CODE" => array('BASE'),	         // Тип цены
        "ELEMENT_SORT_FIELD" => $sortField1,     // Поле сортировки
	"ELEMENT_SORT_FIELD2" => $sortField2,
	"ELEMENT_SORT_ORDER" => $sortOrder1,    // SORT_ORDER Направление сортировки
	"ELEMENT_SORT_ORDER2" => $sortOrder2,
        ...
        # uniqcle
        "SORT_AVAILABLE" => [
             'NAME' => 'По названию',
            'COST_MAX_MIN' =>'Сначала дорогие',
            'COST_MIN_MAX' => 'Сначала дешевые',
            'NEW' => 'Новинки',
            'RATING' => 'Популярные',
        ],
        "SORT_NOW" => $paramSort
	)
);?>
</section>
<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/footer.php");?>
```
На странице ```template.php```
```php
<? if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true) die(); ?>
<?php
use Bitrix\Main\Application,
    Bitrix\Main\Web\Uri;
?>
<?php define('SKILLBOX_ODD', true); ?>

<?php
//pre($arResult);
//pre( $arParams, 1);
$request = Application::getInstance()->getContext()->getRequest();
$uriString = $request->getRequestUri();
$uri = new Uri($uriString);                    // Получаем объект
?>

<section class="catalog-list">
    <h1><?=$arResult['NAME'];?></h1>

    <form action="#" class="form-sort">
        <label>Сортировать по</label>

        <select class="sort js_sort_event">

            <?php foreach($arParams['SORT_AVAILABLE'] as $code => $name): ?>
            <?php
                $uri->deleteParams(array("SORT_BY"));
                $uri->addParams(array("SORT_BY" => $code));
                $redirect = $uri->getUri();
                ?>
                <option value="<?=$redirect;?>"<?php if($code == $arParams['SORT_NOW']): ?> selected="selected" <?php endif; ?>>
                <?=$name;?>
            </option>

            <?php endforeach; ?>
        </select>

        <a href="#" class="sort-form"> </a>

        <!--<a href="#" class="sort-form sort-desc"> </a>-->

        <label>Показать</label>
        <select class="sort">
            <option value="0">12 на странице</option>
            <option value="1">24 на странице</option>
        </select>
    </form>

    <?php foreach($arResult['ITEMS'] as $arItem): ?>
    <!--товары-->
    ...
```
На странице ```script.js```
```javascript
$(function(){
    $('.js_sort_event').on('change', function(e){
        e.preventDefault();
        window.location.href = $(this).val();
        return false;
    });
});
```

### Page Element Count
```catalog_tech/index.php```

```php
<?php
$paramElemCount = \Bitrix\Main\Application::getInstance()->getContext()->getRequest()->getQueryList()->get('ELEMCOUNT');

$paramElemCount = (int)$paramElemCount;

if(empty($paramElemCount)){
    $paramElemCount = 6;
}
?>

<?$APPLICATION->IncludeComponent("bitrix:catalog.section",
    "skillbox_section",
    Array(
    ...
    "PAGE_ELEMENT_COUNT" => $paramElemCount,	// Количество элементов на странице
    ...
    #paramElementCount
    "PARAM_ELEMENT_COUNT" => [
        6 => "6",
        12 => "12"
    ],
    "COUNT_DEFAULT" => $paramElemCount // Кол-во на странице по умолч.
    ),
    false
);?>
</section>
<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/footer.php");?>
```
Шаблон ```/local/templates/skillbox/components/bitrix/catalog.section/skillbox_section/template.php```
```php
...
<label>Показать</label>
        <select class="sort js_count_event">
                <?php foreach($arParams['PARAM_ELEMENT_COUNT'] as $keyElem => $itemElem ): ?>
                <?php
                    $uri->deleteParams(array('ELEMCOUNT'));
                    $uri->addParams(array('ELEMCOUNT' => $keyElem));
                    $redirect = $uri->getUri();
                ?>
                <option value="<?=$redirect;?>" <?php if($keyElem == $arParams['COUNT_DEFAULT']) echo "selected = selected"; ?>><?=$itemElem;?> на странице</option>
                <?php endforeach; ?>
        </select>
```
```script.js```
```js
$(function(){
	$('.js_sort_event').on('change', function(e){
		e.preventDefault();
		window.location.href = $(this).val();
		return false;
	});


	$('.js_count_event').on('change', function(e){
		e.preventDefault();
		window.location.href = $(this).val();
		return false;
	});
});
```