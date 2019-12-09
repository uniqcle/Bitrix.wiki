### Подключение CSS и JS файлов в компоненте
в template.php:
```php
<? if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true) die();

  $this->addExternalCss($templateFolder."/css/owl.carousel.css");
  $this->addExternalCss($templateFolder."/css/owl.theme.default.css");

  $this->addExternalJS( $templateFolder.'/js/jquery.min.js' );
  $this->addExternalJS( $templateFolder.'/js/owl.carousel.js' );
  ?>

```
в component_epilog.php
```php
$this->getTemplate()->addExternalCss("/local/addcss.css");
```