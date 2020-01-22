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