```ProductTable``` - класс для работы с таблицей товаров торговых каталогов. Не предназначен для модификации данных.

https://estrin.pw/bitrix-d7-snippets/s/producttable/

https://gricuk.ru/lp/blog/item/runtime-otnosheniya-v-bitriks-orm-d7/

https://dev.1c-bitrix.ru/community/blogs/vws/about-poor-product-say-a-word.php

https://qna.habr.com/q/488557



## Deprecated

### ```CCatalogProduct::Add()```

<details> 
<summary> Добавляет параметры товара к элементу  </summary> 

```php
    //Заполняем стандартные поля Элемента
    $arFields = [
        'NAME'              => $product['NAME'],
        'IBLOCK_ID'         => CONST_IBLOCK_ID,  //ID инфоблока
        'IBLOCK_SECTION_ID' => CONST_SECTION_ID, //ID раздела
        'CODE'              => $product['CODE'],
        'DETAIL_TEXT'       => $product['DESCRIPTION'],
        'PROPERTY_VALUES'   => $arProps,
        'ACTIVE'            => 'Y'
    ];

    //Добавили элемент
    if ($elemID = $elemObj->Add($arFields)) {

        //Элемент инфоблока создан.
        //Теперь превращаем его в товар. Для примера зададим товару общее количество и вес.
        $arFields = [
            'ID'                  => $elemID,
            'QUANTITY'            => 1,
            'PURCHASING_CURRENCY' => 'USD',
            'WEIGHT'              => 100
        ];

        //Добавили св-ва торг. каталога
        CCatalogProduct::Add($arFields);
    }
```