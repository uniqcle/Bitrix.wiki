### CFile::ResizeImageGet
```php
    protected function doAction()
    {
        $this->arResult['ITEMS'] = [];

        $rsItems = CIBlockElement::GetList(
           ['ID' => 'ASC'], //порядок
            ['ACTIVE' => 'Y', 'IBLOCK_ID' => $this->arParams['IBLOCK_ID']], //фильтр
           false,
           ['nTopCount' => $this->arParams['COUNT_SLIDER']], //pagination
            ['IBLOCK_ID', 'ID', 'DETAIL_PICTURE', 'NAME' ] //selection
        );

        while($sliderItem = $rsItems -> Fetch() ){
            $this->arResult['ITEMS'][$sliderItem['ID']]  = $sliderItem;

            $file = CFile::ResizeImageGet(
                    $sliderItem['DETAIL_PICTURE'],
                    ["width"=>100, "height"=>50],
                    BX_RESIZE_IMAGE_PROPORTIONAL,
                    false,
                    false,
                    false,
                    false
            );

            $this->arResult['ITEMS'][$sliderItem['ID']]['DETAIL_PICTURE'] = $file['src'];

        }


        if (!$this->arResult['ITEMS']) {
            $this->AbortResultCache();
        }
    }
```