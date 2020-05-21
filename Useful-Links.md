## GitHub
* [https://github.com/studiofact/wiki-bitrix/wiki](https://github.com/studiofact/wiki-bitrix/wiki)
* [https://github.com/sidigi/bitrix-info/wiki](https://github.com/sidigi/bitrix-info/wiki)

## Courses
* [Академия 1С-Битрикс](https://academy.1c-bitrix.ru/training/course/)
* [WebForMySelf](https://webformyself.com/bitrix/)
* [КурсДремина](https://www.youtube.com/watch?v=JioES6mkKQU&list=PLKwWIWQrJ6ZoJ2mu2vJxrssHjDqOmp06_)
* [КурсБазарова](https://camouf.ru/video/new_store/)
* [Битриксоид из Колхоза](https://www.youtube.com/watch?v=C5NPAUapwuU&list=PLy4Hf2Vh5ftbtGha_zNMVkgikeJRwOyqS&index=1)
* [КурсАлександраЛырмина](https://www.youtube.com/watch?v=eh6anywHL-U&index=1&list=PLoFURCeom_FW69pa7TQNpMsBE2s2gdu-y)
* [TechVideo](http://www.teachvideo.ru/course/130)
* [ДенисГорелов](https://www.youtube.com/watch?v=xfBk3DTgheI&list=PL8pp2EAvIK-JoNuEQUoBYgVp6DgMV9Ni2)
* [ДмитрийАкифьев](https://www.youtube.com/user/akifjevda/videos)
* [KatrinaNeva](https://www.youtube.com/watch?v=RrfOj3XXIrU&list=PLL7XEpvijjxji2NgdC-ZyUhuJJRvpa3Nz)
* [Dimos](https://www.youtube.com/watch?v=rPUb-thW3eA&list=PLloc5hlT7wzyBwD_YeWFyrG7KDhS5kE4U)
* [Открытая школа разработчиков 1С-Битрикс](https://www.youtube.com/watch?v=UPgTFZCulLQ&index=1&list=PLJBMJxtVVkSHE7TMEPQ35GFnA5nxHJaUa)

## Useful Functions
Преобразует объект в массив
```php
function xml2array($xmlObject, $out = []){
    foreach( (array)$xmlObject as $index => $node){
        $out[$index] = (is_object($node)) ? xml2array($node) : $node;
    }
    return $out;
}
```