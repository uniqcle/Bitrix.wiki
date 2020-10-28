* [File Structure](https://github.com/uniqcle/Bitrix/wiki/Module#file-structure)
* [Installing](https://github.com/uniqcle/Bitrix/wiki/Module#installing)
* [Set/Get in ```.settings.php```](https://github.com/uniqcle/Bitrix/wiki/Module#setget-in-settingsphp)
* [```checkModules()``` in component](https://github.com/uniqcle/Bitrix/wiki/Module#checkmodules-in-component)
* [Options page](https://github.com/uniqcle/Bitrix/wiki/Module#options-page)

## File Structure
```
local 
- modules
  - uniqcle.first //id модуля
    - install
      - components
      - index.php
      - version.php
    - lib          // все классы
    - lang
    - options.php   // настройки модуля
    - include.php
```
[Структура файлов](https://dev.1c-bitrix.ru/learning/course/index.php?COURSE_ID=43&LESSON_ID=2823&LESSON_PATH=3913.3435.4609.2823)

<details> 
<summary> Sample </summary> 

> ```local/modules/uniqcle.first/install/index.php```

```php
use Bitrix\Main\Localization\Loc;

Loc::loadMessages(__FILE__);

Class uniqcle_first extends CModule
{
    var $MODULE_ID = "uniqcle.first";
    var $MODULE_VERSION;
    var $MODULE_VERSION_DATE;
    var $MODULE_NAME;
    var $MODULE_DESCRIPTION;
    var $MODULE_CSS;
    var $MODULE_GROUP_RIGHTS = "Y";

    function __construct()
    {
        $arModuleVersion = array();

        include(__DIR__.'/version.php');

        $this->MODULE_VERSION = $arModuleVersion["VERSION"];
        $this->MODULE_VERSION_DATE = $arModuleVersion["VERSION_DATE"];

        $this->MODULE_NAME = 'Модуль uniqcle.first';
        $this->MODULE_DESCRIPTION = 'Описание модуля uniqcle.first';
    }


    function InstallDB($install_wizard = true)
    {
        RegisterModule("uniqcle.first");
        return true;
    }

    function UnInstallDB($arParams = Array())
    {
        UnRegisterModule("uniqcle.first");
        return true;
    }

    function InstallEvents()
    {
        return true;
    }

    function UnInstallEvents()
    {
        return true;
    }

    function InstallFiles()
    {
        return true;
    }

    function UnInstallFiles()
    {
        return true;
    }

    function DoInstall()
    {
        $this->InstallFiles();
        $this->InstallDB(false);
    }

    function DoUninstall()
    {
        $this->UnInstallDB(false);
    }
}
```

> ```local/modules/uniqcle.first/install/version.php```

```php
$arModuleVersion = array(
    "VERSION"      => "0.0.1",
    "VERSION_DATE" => "2020-10-27 11:03:00"
);
```

> ```local/modules/uniqcle.first/lib/utils.php```

```php
namespace Uniqcle\First;

class Utils {
    public $param;

    public function doany(){
        echo '12345';
    }
}
```

> ```in code```

```php
<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/header.php");
use Bitrix\Main\Loader;
use Uniqcle\First\Utils;

Loader::includeModule("uniqcle.first");

Utils::doany();
?>

<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/footer.php");?>
```

</details>

## Installing 

<details> 
<summary> index.php </summary> 

> ```local/modules/uniqcle.d7/install/index.php``` 

```php

use \Bitrix\Main\Localization\Loc;
use \Bitrix\Main\Config as Conf;
use \Bitrix\Main\Config\Option;
use \Bitrix\Main\Loader;
use \Bitrix\Main\Entity\Base;
use \Bitrix\Main\Application;

Loc::loadMessages(__FILE__); // Подключаем Loc файлы

Class uniqcle_d7 extends CModule {

    var $exclusionAdminFiles;

    function __construct()
    {
        $arModuleVersion = array();
        include(__DIR__."/version.php");

        $this->exclusionAdminFiles=array(
            '..',
            '.',
            'menu.php',
            'operation_description.php',
            'task_description.php'
        );

        $this->MODULE_ID = 'uniqcle.d7';
        $this->MODULE_VERSION = $arModuleVersion["VERSION"];
        $this->MODULE_VERSION_DATE = $arModuleVersion["VERSION_DATE"];
        $this->MODULE_NAME = Loc::getMessage("UNIQCLE_D7_MODULE_NAME");
        $this->MODULE_DESCRIPTION = Loc::getMessage("UNIQCLE_D7_MODULE_DESC");

        $this->PARTNER_NAME = Loc::getMessage("UNIQCLE_D7_PARTNER_NAME");
        $this->PARTNER_URI = Loc::getMessage("UNIQCLE_D7_PARTNER_URI");

        $this->MODULE_SORT = 1;
        $this->SHOW_SUPER_ADMIN_GROUP_RIGHTS='Y';
        $this->MODULE_GROUP_RIGHTS = "Y";
    }

    //Проверяем что система поддерживает D7
    public function isVersionD7()
    {
        return CheckVersion(\Bitrix\Main\ModuleManager::getVersion('main'), '14.00.00');
    }

    //Определяем место размещения модуля
    public function GetPath($notDocumentRoot=false)
    {
        if($notDocumentRoot)
            return str_ireplace(Application::getDocumentRoot(),'',dirname(__DIR__));
        else
            return dirname(__DIR__);
    }

    function InstallDB($install_wizard = true)
    {
        //RegisterModule("uniqcle.d7");
        return true;
    }

    function UnInstallDB($arParams = Array())
    {
        // UnRegisterModule("uniqcle.d7");
        return true;
    }

    function InstallEvents()
    {
        \Bitrix\Main\EventManager::getInstance()->registerEventHandler($this->MODULE_ID, 'TestEventD7', $this->MODULE_ID, '\Uniqcle\D7\Event', 'eventHandler');
    }

    function UnInstallEvents()
    {
        \Bitrix\Main\EventManager::getInstance()->unRegisterEventHandler($this->MODULE_ID, 'TestEventD7', $this->MODULE_ID, '\Uniqcle\D7\Event', 'eventHandler');
    }

    function InstallFiles()
    {
        $path=$this->GetPath()."/install/components";

        if(\Bitrix\Main\IO\Directory::isDirectoryExists($path))
            CopyDirFiles($path, $_SERVER["DOCUMENT_ROOT"]."/bitrix/components", true, true);
        else
            throw new \Bitrix\Main\IO\InvalidPathException($path);

        if (\Bitrix\Main\IO\Directory::isDirectoryExists($path = $this->GetPath() . '/admin'))
        {
            CopyDirFiles($this->GetPath() . "/install/admin/", $_SERVER["DOCUMENT_ROOT"] . "/bitrix/admin"); //если есть файлы для копирования
            if ($dir = opendir($path))
            {
                while (false !== $item = readdir($dir))
                {
                    if (in_array($item,$this->exclusionAdminFiles))
                        continue;
                    file_put_contents($_SERVER['DOCUMENT_ROOT'].'/bitrix/admin/'.$this->MODULE_ID.'_'.$item,
                        '<'.'? require($_SERVER["DOCUMENT_ROOT"]."'.$this->GetPath(true).'/admin/'.$item.'");?'.'>');
                }
                closedir($dir);
            }
        }

        return true;
    }

    function UnInstallFiles()
    {
        \Bitrix\Main\IO\Directory::deleteDirectory($_SERVER["DOCUMENT_ROOT"] . '/bitrix/components/uniqcle/');

        if (\Bitrix\Main\IO\Directory::isDirectoryExists($path = $this->GetPath() . '/admin')) {
            DeleteDirFiles($_SERVER["DOCUMENT_ROOT"] . $this->GetPath() . '/install/admin/', $_SERVER["DOCUMENT_ROOT"] . '/bitrix/admin');
            if ($dir = opendir($path)) {
                while (false !== $item = readdir($dir)) {
                    if (in_array($item, $this->exclusionAdminFiles))
                        continue;
                    \Bitrix\Main\IO\File::deleteFile($_SERVER['DOCUMENT_ROOT'] . '/bitrix/admin/' . $this->MODULE_ID . '_' . $item);
                }
                closedir($dir);
            }
        }
        return true;
    }

    function DoInstall()
    {

        global $APPLICATION;
        if($this->isVersionD7())
        {
            \Bitrix\Main\ModuleManager::registerModule($this->MODULE_ID);   // Регистрация модуля

            // $this->InstallDB();     // Создаются таблицы в БД
            $this->InstallEvents();   // Регистрация обработчиков
            $this->InstallFiles();    // Копирование файлов

            #работа с .settings.php

            // Кол-во установок хранятся в секции install
            $configuration = Conf\Configuration::getInstance();
            $uniqcle_module_d7=$configuration->get('uniqcle_module_d7');
            $uniqcle_module_d7['install']=$uniqcle_module_d7['install']+1;
            $configuration->add('uniqcle_module_d7', $uniqcle_module_d7);
            $configuration->saveConfiguration();

            #работа с .settings.php
        }
        else
        {
            $APPLICATION->ThrowException(Loc::getMessage("UNIQCLE_D7_INSTALL_ERROR_VERSION"));
        }

        $APPLICATION->IncludeAdminFile(Loc::getMessage("UNIQCLE_D7_INSTALL_TITLE"), $this->GetPath()."/install/step.php");
    }

    function DoUninstall()
    {
       global $APPLICATION;

        $context = Application::getInstance()->getContext();
        $request = $context->getRequest();

        if($request["step"]<2)
        {
            $APPLICATION->IncludeAdminFile(Loc::getMessage("UNIQCLE_D7_UNINSTALL_TITLE"), $this->GetPath()."/install/unstep1.php");
        }
        elseif($request["step"]==2)
        {
            $this->UnInstallFiles();
            $this->UnInstallEvents();

            if($request["savedata"] != "Y")
                $this->UnInstallDB();

            \Bitrix\Main\ModuleManager::unRegisterModule($this->MODULE_ID);

            #работа с .settings.php
            // Подсчитываем кол-во удалений
            $configuration = Conf\Configuration::getInstance();
            $uniqcle_module_d7=$configuration->get('uniqcle_module_d7');
            $uniqcle_module_d7['uninstall']=$uniqcle_module_d7['uninstall']+1;
            $configuration->add('uniqcle_module_d7', $uniqcle_module_d7);
            $configuration->saveConfiguration();
            #работа с .settings.php

            $APPLICATION->IncludeAdminFile(Loc::getMessage("UNIQCLE_D7_UNINSTALL_TITLE"), $this->GetPath()."/install/unstep2.php");
        }
    }

    function GetModuleRightList()
    {
        return array(
            "reference_id" => array("D","K","S","W"),
            "reference" => array(
                "[D] ".Loc::getMessage("ACADEMY_D7_DENIED"),
                "[K] ".Loc::getMessage("ACADEMY_D7_READ_COMPONENT"),
                "[S] ".Loc::getMessage("ACADEMY_D7_WRITE_SETTINGS"),
                "[W] ".Loc::getMessage("ACADEMY_D7_FULL"))
        );
    }
}
```

</details> 

<details> 
<summary> step.php </summary> 

> ```local/modules/uniqcle.d7/install/step.php``` 

```php
use \Bitrix\Main\Localization\Loc;

if (!check_bitrix_sessid())
    return;

#работа с .settings.php

// id секции uniqcle_module_d7 для хранения данных
$install_count=\Bitrix\Main\Config\Configuration::getInstance()->get('uniqcle_module_d7');

// Проверяем установлено ли кеширование и выводим на последнем шаге ошибку, если не установлено кеш-е. ID сексции
$cache_type=\Bitrix\Main\Config\Configuration::getInstance()->get('cache');

#работа с .settings.php

// получаем объект, кот. содержит последнее сообщение об ошибке. Метод old core
if ($ex = $APPLICATION->GetException())
    echo CAdminMessage::ShowMessage(array(
        "TYPE" => "ERROR",
        "MESSAGE" => Loc::getMessage("MOD_INST_ERR"), // Сообщение в языковой коснтанте
        "DETAILS" => $ex->GetString(),  // Текст сообщения об ошибке
        "HTML" => true,
    ));
else // Если не смогли получить объект с последней ошибкой, то выводим сообщение об успешной установке
    echo CAdminMessage::ShowNote(Loc::getMessage("MOD_INST_OK"));


#работа с .settings.php
// Вывод инфо о кол-во установок
echo CAdminMessage::ShowMessage(array("MESSAGE"=>Loc::getMessage("UNIQCLE_D7_INSTALL_COUNT").$install_count['install'],"TYPE"=>"OK"));


//Проверка массива и вывод ошибки
if(!$cache_type['type'] || $cache_type['type']=='none')
    echo CAdminMessage::ShowMessage(array("MESSAGE"=>Loc::getMessage("UNIQCLE_D7_NO_CACHE"),"TYPE"=>"ERROR"));

#работа с .settings.php
?>


<form action="<?echo $APPLICATION->GetCurPage(); ?>">
    <input type="hidden" name="lang" value="<?echo LANGUAGE_ID ?>">
    <input type="submit" name="" value="<?echo Loc::getMessage("MOD_BACK"); ?>">
<form>
```

</details>

<details> 
<summary> unstep1.php </summary> 

> ```local/modules/uniqcle.d7/install/unstep1.php``` 

```php
use \Bitrix\Main\Localization\Loc;

if (!check_bitrix_sessid())
	return;

Loc::loadMessages(__FILE__);
?>

<?echo $APPLICATION->GetCurPage()?>

<form action="<?echo $APPLICATION->GetCurPage()?>">
<?=bitrix_sessid_post()?>
	<input type="hidden" name="lang" value="<?echo LANGUAGE_ID?>">
	<input type="hidden" name="id" value="uniqcle.d7">
	<input type="hidden" name="uninstall" value="Y">
	<input type="hidden" name="step" value="2">

    <?echo CAdminMessage::ShowMessage(Loc::getMessage("MOD_UNINST_WARN"))?>

    <p><?echo Loc::getMessage("MOD_UNINST_SAVE")?></p>
	<p>
        <input type="checkbox" name="savedata" id="savedata" value="Y" checked>
        <label for="savedata">
            <?echo Loc::getMessage("MOD_UNINST_SAVE_TABLES")?>
        </label>
    </p>
	<input type="submit" name="" value="<?echo Loc::getMessage("MOD_UNINST_DEL")?>">
</form>
```

</details>

<details> 
<summary> unstep2.php </summary> 

> ```local/modules/uniqcle.d7/install/unstep2.php``` 

```php
use \Bitrix\Main\Localization\Loc;

if (!check_bitrix_sessid())
	return;

#работа с .settings.php

$install_count=\Bitrix\Main\Config\Configuration::getInstance()->get('uniqcle_module_d7');

#работа с .settings.php

if ($ex = $APPLICATION->GetException())
	echo CAdminMessage::ShowMessage(array(
		"TYPE" => "ERROR",
		"MESSAGE" => Loc::getMessage("MOD_UNINST_ERR"),
		"DETAILS" => $ex->GetString(),
		"HTML" => true,
	));
else
	echo CAdminMessage::ShowNote(Loc::getMessage("MOD_UNINST_OK"));

#работа с .settings.php

echo CAdminMessage::ShowMessage(array("MESSAGE"=>Loc::getMessage("UNIQCLE_D7_UNINSTALL_COUNT").$install_count['uninstall'],"TYPE"=>"OK"));

#работа с .settings.php
?>
<form action="<?echo $APPLICATION->GetCurPage(); ?>">
	<input type="hidden" name="lang" value="<?echo LANGUAGE_ID?>">
	<input type="submit" name="" value="<?echo Loc::getMessage("MOD_BACK"); ?>">
<form>
```

</details>

## ```RegisterModuleDependences()```

> явное

```php
if (Loader::includeModule("uniqcle.d7")){
  Test::test();
}
```

> с помощью событий

```php
// регистрация обработчика: когда в модуле init_module возникнет событие OnSomeEvent
// будет вызван метод CMyModuleClass::Handler модуля handler_module
RegisterModuleDependences(
    "init_module", "OnSomeEvent",
    "handler_module", "CMyModuleClass", "Handler"
    );
```

<details> 
<summary> UnRegisterModuleDependences </summary> 

```php
//при установке
function InstallDB($arModuleParams = array()){
   RegisterModule("mymodule");
   RegisterModuleDependences("iblock", "OnAfterIBlockElementAdd", "aristov.vtenders", '\Aristov\VTenders\Tools', "saveEventHandler");
   ...
}

//при деинсталляции модуля
function UnInstallDB() {
   COption::RemoveOption("mymodule");
   UnRegisterModuleDependences("iblock", "OnAfterIBlockElementAdd", "aristov.vtenders", "Tools", "saveEventHandler");
   UnRegisterModule("mymodule");  
   return true;
}
```

</details>

## ```Set/Get in .settings.php```

```Bitrix\Main\Config\Configuration```

<details> 
<summary> Проверка секции кеширования </summary> 

> ```local/modules/uniqcle.d7/install.php```

```php
// Проверяем установлено ли кеширование и выводим на последнем шаге ошибку, если не установлено кеш-е. ID сексции
$cache_type=\Bitrix\Main\Config\Configuration::getInstance()->get('cache');
...
//Проверка массива и вывод ошибки
if(!$cache_type['type'] || $cache_type['type']=='none')
    echo CAdminMessage::ShowMessage(array("MESSAGE"=>Loc::getMessage("UNIQCLE_D7_NO_CACHE"),"TYPE"=>"ERROR"));
```

</details>

<details> 
<summary> Запись и получение своих данных в .settings.php </summary> 

```local/modules/uniqcle.d7/install/index.php```

```php
function DoInstall(){
  ...
  // Кол-во установок хранятся в секции install
  $configuration = Conf\Configuration::getInstance();
  $uniqcle_module_d7=$configuration->get('uniqcle_module_d7');
  $uniqcle_module_d7['install']=$uniqcle_module_d7['install']+1;
  $configuration->add('uniqcle_module_d7', $uniqcle_module_d7);
  $configuration->saveConfiguration();
...
}
function DoUninstall(){
  ...
  // Подсчитываем кол-во удалений
  $configuration = Conf\Configuration::getInstance();
  $uniqcle_module_d7=$configuration->get('uniqcle_module_d7');
  $uniqcle_module_d7['uninstall']=$uniqcle_module_d7['uninstall']+1;
  $configuration->add('uniqcle_module_d7', $uniqcle_module_d7);
  $configuration->saveConfiguration();
 ...
}
```

```local/modules/uniqcle.d7/install/step.php```

```php
// id секции uniqcle_module_d7 для хранения данных
$install_count=\Bitrix\Main\Config\Configuration::getInstance()->get('uniqcle_module_d7');
...
// Вывод инфо о кол-во установок
echo CAdminMessage::ShowMessage(array("MESSAGE"=>Loc::getMessage("UNIQCLE_D7_INSTALL_COUNT").$install_count['install'],"TYPE"=>"OK"));
...
```

```local/modules/uniqcle.d7/install/unstep2.php```

```php
$install_count=\Bitrix\Main\Config\Configuration::getInstance()->get('uniqcle_module_d7');
...
echo CAdminMessage::ShowMessage(array("MESSAGE"=>Loc::getMessage("UNIQCLE_D7_UNINSTALL_COUNT").$install_count['uninstall'],"TYPE"=>"OK"));
```

```.settings.php```

```
...
  'uniqcle_module_d7' =>
  array (
    'value' => 
    array (
      'uninstall' => 1,
      'install' => 1,
    ),
    'readonly' => false,
  ),
```

</details>

## ```checkModules()``` in component

```php
use \Bitrix\Main\Loader;
use \Bitrix\Main\Localization\Loc;

class D7Class extends CBitrixComponent
{
    var $test;

    protected function checkModules()
    {
        if (!Loader::includeModule('uniqcle.d7'))
        {
            ShowError(Loc::getMessage('UNIQCLE_D7_MODULE_NOT_INSTALLED'));
            return false;
        }

        return true;
    }

    public function executeComponent()
    {
        $this -> includeComponentLang('class.php');

        if($this -> checkModules())
        {
            /*Ваш код*/

            $this->includeComponentTemplate();
        }
    }
}
```
## Options page

> Хранение (БД)

таблица ```b_option```

Доступ - класс ```Bitrix\Main\Config\Option```

* ```get($moduleId,$name,$default="",$siteId=false)```	

* ```set($moduleId,$name,$value="",$siteId=false)```

* ```delete($moduleId,$filter=array())```
