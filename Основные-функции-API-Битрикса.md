# Основные функции API Битрикса #
### Изображения ###
- [CFile::ResizeImageGet Обработка превью "на лету"](https://github.com/uniqcle/Bitrix/wiki/%D0%9E%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D1%8B%D0%B5-%D1%84%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%B8-API-%D0%91%D0%B8%D1%82%D1%80%D0%B8%D0%BA%D1%81%D0%B0#cfileresizeimageget-%D0%9E%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D0%BF%D1%80%D0%B5%D0%B2%D1%8C%D1%8E-%D0%BD%D0%B0-%D0%BB%D0%B5%D1%82%D1%83)
### Корзина ###
### Пользователь ###
### Инфоблок ###
### Меню ###

### Изображения ###

#### CFile::ResizeImageGet Обработка превью "на лету"  #### 
```php
//Блок элементов
<div class="element_list">
<?foreach($arResult["ITEMS"] as $cell=>$arElement):
//Возможность редактирования элементов
  $this->AddEditAction($arElement['ID'], $arElement['EDIT_LINK'], CIBlock::GetArrayByID($arParams["IBLOCK_ID"], "ELEMENT_EDIT"));
  $this->AddDeleteAction($arElement['ID'], $arElement['DELETE_LINK'], CIBlock::GetArrayByID($arParams["IBLOCK_ID"], "ELEMENT_DELETE"), array("CONFIRM" => GetMessage('CT_BCS_ELEMENT_DELETE_CONFIRM')));

         //Обработка превью "на лету"
         $file = CFile::ResizeImageGet(
                $arElement["PREVIEW_PICTURE"], 
                ["width" => 90, "height" => 90], 
                BX_RESIZE_IMAGE_EXACT, 
                true);  
                $arElement["PREVIEW_PICTURE"]["SRC"] = $file['src'];
  ?>

//Блок элемента
 <div class="item_elem" id="<?=$this->GetEditAreaId($arElement['ID']);?>">
//Вызов изображения
<div class="pic"><a href="<?=$arElement["DETAIL_PAGE_URL"]?>"><img src="<?=$arElement["PREVIEW_PICTURE"]["SRC"]?>" alt="<?=$arElement["NAME"]?>"></a></div>

</div>
</div>
```
 