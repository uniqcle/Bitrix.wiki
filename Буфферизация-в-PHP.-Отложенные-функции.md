Буферизация. Простой вариант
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