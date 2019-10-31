Преобразует объект в массив
```php
function xml2array($xmlObject, $out = []){
    foreach( (array)$xmlObject as $index => $node){
        $out[$index] = (is_object($node)) ? xml2array($node) : $node;
    }
    return $out;
}
```