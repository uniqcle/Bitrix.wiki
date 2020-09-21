Компонент ```/bitrix/components/bitrix/system.pagenavigation/``` 

### Шаги 

* Копируем компонент на локалку
* Копируем компонент в свой шаблон
* Далее подключаем его к ```catalog.section```
* Модифицируем


**Копируем в ```/bitrix/components/bitrix/``` на локалку**

- В PhpStorm ```Remove Path From Excluded``` на папке ```bitrix```
- На папке ```system.pagenavigation``` нажимаем ```Download from here``` (загружаем только этот компонент)
- На папке ```bitrix``` нажимаем ```Exclude Path``` (обратно исключаем папки от отслеживание)

**Копируем в свой шаблон**
- Создаем папку ```system.pagenavigation``` в ```local/templates/skillbox/components/bitrix/```
- Копируем шаблон ```.default``` в ```local/templates/skillbox/components/bitrix/system.pagenavigation``` и заменяем его на ```skillbox```
- Удаляем ```/bitrix/components/bitrix/system.pagenavigation``` на локалке

**Подключаем его к ```catalog.section```**
- Называем шаблон. Например, ```skillbox```
- В параметрах ```catalog.section``` подключаем
```php
...
"PAGER_TEMPLATE" => "skillbox",	// Шаблон постраничной навигации
...
```

**Модифицируем**
- Выводим ```arResult``` в шаблоне ```catalog.section```
- Все что содержит ```NAV``` может понадобиться, в частности ```$arResult['NAV_STRING']``` содержит html-код
- В параметрах ```catalog.section```
```php
...
"PAGE_ELEMENT_COUNT" => "18",	// Количество элементов на странице
...
```
- Переносим верстку в шаблон ```system.pagenavigation```

```php
[NavRecordCount] => 12  // Общее кол-во записей
[NavPageCount] => 6     // Кол-во страниц
[NavPageNomer] => 1     // Номер активной страницы
```

```local/templates/skillbox/components/bitrix/system.pagenavigation/skillbox/template.php```

<details> 
<summary> Шаблон template  </summary> 

```php
<?if(!defined("B_PROLOG_INCLUDED") || B_PROLOG_INCLUDED!==true)die();
/** @var array $arParams */
/** @var array $arResult */
/** @global CMain $APPLICATION */
/** @global CUser $USER */
/** @global CDatabase $DB */
/** @var CBitrixComponentTemplate $this */
/** @var string $templateName */
/** @var string $templateFile */
/** @var string $templateFolder */
/** @var string $componentPath */
/** @var CBitrixComponent $component */
$this->setFrameMode(true);

if(!$arResult["NavShowAlways"])
{
	if ($arResult["NavRecordCount"] == 0 || ($arResult["NavPageCount"] == 1 && $arResult["NavShowAll"] == false))
		return;
}

$strNavQueryString = ($arResult["NavQueryString"] != "" ? $arResult["NavQueryString"]."&amp;" : "");
$strNavQueryStringFull = ($arResult["NavQueryString"] != "" ? "?".$arResult["NavQueryString"] : "");
// Верх оставляем
?>

<!-- Условие обратной сортировки пагинации -->
<!-- до else можно код не править -->
<?if($arResult["bDescPageNumbering"] === true):?>

	<?=$arResult["NavFirstRecordShow"]?> <?=GetMessage("nav_to")?> <?=$arResult["NavLastRecordShow"]?> <?=GetMessage("nav_of")?> <?=$arResult["NavRecordCount"]?><br /></font>

 	<?if ($arResult["NavPageNomer"] < $arResult["NavPageCount"]):?>...<?endif?>

	<?while($arResult["nStartPage"] >= $arResult["nEndPage"]):?>...<?endwhile?>

	<?if ($arResult["NavPageNomer"] > 1):?>...<?endif?>


<?else:?>


<!-- Если больше чем одна страничка, показываем блок с пагинацией-->
<!-- в принципе можно и не ставить это условие -->
<?php if($arResult['NavPageCount'] > 1): ?>

    <section class="pagination-block">

    <!-- Предыдущая -->
    <!--Если текущий страница больше чем 1, т.е находимся не на первой-->
    <!-- в этом случае нам нужна ссылка на предыдущую страницу -->
	<?if ($arResult["NavPageNomer"] > 1):?>

		<?if($arResult["bSavePage"]):?>

			<a class="key" href="<?=$arResult["sUrlPath"]?>?<?=$strNavQueryString?>PAGEN_<?=$arResult["NavNum"]?>=<?=($arResult["NavPageNomer"]-1)?>"><?=GetMessage("nav_prev")?></a>

		<?else:?>
            <!-- Дополнительная провка. Если больше чем 2-я страничка-->
			<?if ($arResult["NavPageNomer"] > 2):?>
				<a class="key" href="<?=$arResult["sUrlPath"]?>?<?=$strNavQueryString?>PAGEN_<?=$arResult["NavNum"]?>=<?=($arResult["NavPageNomer"]-1)?>"><?=GetMessage("nav_prev")?></a>
			<?else:?>
				<a class="key" href="<?=$arResult["sUrlPath"]?><?=$strNavQueryStringFull?>"><?=GetMessage("nav_prev")?></a>
			<?endif?>
		<?endif?>


	<?endif?>


    <!-- Номера страниц-->
    <div class="pagination-page">
    <!-- Цикло пока стартовая страница меньше конечной страницы-->
	<?while($arResult["nStartPage"] <= $arResult["nEndPage"]):?>
        <!-- Если текущая страница -->
		<?if ($arResult["nStartPage"] == $arResult["NavPageNomer"]):?>

            <a href="#" class="key active"><?=$arResult["nStartPage"]?></a>

		<?elseif($arResult["nStartPage"] == 1 && $arResult["bSavePage"] == false):?>
			<a class = "key" href="<?=$arResult["sUrlPath"]?><?=$strNavQueryStringFull?>"><?=$arResult["nStartPage"]?></a>
		<?else:?>
			<a class = "key" href="<?=$arResult["sUrlPath"]?>?<?=$strNavQueryString?>PAGEN_<?=$arResult["NavNum"]?>=<?=$arResult["nStartPage"]?>"><?=$arResult["nStartPage"]?></a>
		<?endif?>
		<?$arResult["nStartPage"]++?>
	<?endwhile?>

    </div>


    <!-- Блок сколько показано на странице результата -->
	<?if($arResult["NavPageNomer"] < $arResult["NavPageCount"]):?>
		<a class="key" href="<?=$arResult["sUrlPath"]?>?<?=$strNavQueryString?>PAGEN_<?=$arResult["NavNum"]?>=<?=($arResult["NavPageNomer"]+1)?>"><?=GetMessage("nav_next")?></a>
	<?endif?>
        <span class="pagination-text">Показано <?=$arResult["NavFirstRecordShow"]?> <?=GetMessage("nav_to")?> <?=$arResult["NavLastRecordShow"]?> <?=GetMessage("nav_of")?> <?=$arResult["NavRecordCount"]?> результатов </span>

</section>
<?php endif; ?>

<?endif?>


<?if ($arResult["bShowAll"]):?>
<noindex>
	<?if ($arResult["NavShowAll"]):?>
		|&nbsp;<a href="<?=$arResult["sUrlPath"]?>?<?=$strNavQueryString?>SHOWALL_<?=$arResult["NavNum"]?>=0" rel="nofollow"><?=GetMessage("nav_paged")?></a>
	<?else:?>
		|&nbsp;<a href="<?=$arResult["sUrlPath"]?>?<?=$strNavQueryString?>SHOWALL_<?=$arResult["NavNum"]?>=1" rel="nofollow"><?=GetMessage("nav_all")?></a>
	<?endif?>
</noindex>
<?endif?>
```

</details>

В шаблоне ```catalog.section``` выводим пагинацию 
```php
    <?php
    echo $arResult['NAV_STRING'];
    ?>
```
### AdditionallLinks
* [Механизм "Показать еще" в Битрикс ](https://ydmitry.ru/blog/mekhanizm-pokazat-eshche-v-bitriks/)
* [ Ajax подгрузка контента при прокрутке страницы Битрикс ](https://nikolaus.by/blog/programmirovanie/ajax-podgruzka-kontenta-pri-prokrutke-stranitsy-bitriks/)
* [Постраничная навигация](http://www.khtulhu.org.ua/veb-programmirovanie/265-bitriks-getlist-i-postranichnaya-navigatsiya.html)
* [Количество страниц в пагинации 1С-Битрикс](https://alittlebit.ru/blog/vebmasterskaya/1c-bitrix/paginatsiya-1s-bitriks.html)