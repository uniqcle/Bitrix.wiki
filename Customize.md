<details>
<summary> Подключаем свои скрипты в init.php </summary> 

```php
use Bitrix\Main\EventManager;
EventManager::getInstance()->addEventHandler(
	'main',
	'OnEpilog',
	[StrahEvents::class, 'OnEpilog']
);

EventManager::getInstance()->addEventHandler(
	'main',
	'OnProlog',
	[StrahEvents::class, 'OnProlog']
);

class StrahEvents
{
	public static function OnProlog()
	{
		global $USER;
		$arJsConfig = array(
			'custom_start'=>array(
				'js'=>'/local/additional/main.js',
				'css'=>'/local/additional/main.css',
				'rel'=>array()
			)
		);
		foreach ($arJsConfig as $ext => $arExt) {
			\CJSCore::RegisterExt($ext, $arExt);
		}
		CUtil::InitJSCore(array('custom_start'));

	}


	public static function OnBeforePrologHandler()
	{
		CJSCore::Init(array('jquery2'));
	}

	public static function OnEpilog()
	{

	}

}
```

</details>

