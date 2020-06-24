<details> 
<summary> GROUPS </summary> 

</details>

## Structure Complex Component
```local-components-uniqcle```
```
complex.component
  lang
    ru
      .description.php
      .parameters.php
  templates
    .default     
      result-modifier.php
      template.php
  .description.php
  .parameters.php
  component.php
```
## ```.parameters.php```
для настройка простых компонентов и ЧПУ. В файле формируется массив ```$arComponentParameters```, который состоит из двух ключей: ```GROUPS``` и ```PARAMETERS```.
 
В ```GROUPS``` задаются массивы, описывающие разделы (группы) настроек. 
```php
$arComponentParameters = array(
    "GROUPS" => array(
        "LIST"    =>  array(
            "NAME"  =>  "Мои личные списки",
            "SORT"  =>  "300",
        ),
    ),
    "PARAMETERS" => array(
    ...
```

<details> 
<summary> GROUPS </summary> 

По умолчанию, в любом компоненте присутствуют следующие группы:
* ```ADDITIONAL_SETTINGS``` - появляется при указании SET_TITLE;
* ```CACHE_SETTINGS``` - настройки кэша, появляется при указании CACHE_TIME;
* ```SEF_MODE``` - настройки ЧПУ;
* ```URL_TEMPLATES``` - шаблоны ссылок;
* ```VISUAL``` - настройки внешнего вида;
* ```DATA_SOURCE``` - источник данных, ID и TYPE инфоблока;
* ```BASE``` - основные параметры;
* ```AJAX_SETTINGS``` - настройки AJAX.

</details>

