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

<details>
<summary> Через подключенные CSS и JS </summary> 

>  ```local/additional/main.css```

>  ```local/additional/main.js```

```css
/*#crm_scope_detail_c_deal__tab_quote{*/
/*    display: none !important;*/
/*}*/

/*Долг по компаниии: 1000 руб*/
:root {
    --black_red: rgba(254, 44, 49, 0.72);
}

.companyAlert {

    padding-top: 10px;
    padding-bottom: 10px;
    padding-left:10px;
    background-color: var(--black_red);
    color: white;
}
```

```js
// Долг по компаниии: 1000 руб
//
BX.ready(function () {

    let url = window.location.href.split('/');
    let companyID = url[6];

    let urlCompany = "/crm\/company\/details\/" + companyID + "\/";

    // Если мы находимся в компании
    if ( urlCompany === window.location.pathname ) {

        let detailTabs = document.getElementById("company_" + companyID +"_details_tabs");

        if ( detailTabs ) {

            let fd = new FormData();
            fd.append('COMPANY', companyID);

            showAlertDiv( detailTabs );

            // $.ajax({
            //     url: 'get.php',
            //     type: 'post',
            //     data: fd,
            //     contentType: false,
            //     processData: false,
            //     success: function(response){
            //
            //         let showAlert = JSON.parse(response);
            //
            //         if ( showAlert === true ) {
            //
            //             showAlertDiv( detailTabs );
            //
            //         }
            //
            //     },
            // });

        }
    }

});

function showAlertDiv( detailTabs ) {

    var divAlert = document.createElement("div");
    var text = document.createTextNode("Долг по компаниии: 1000 руб");
    divAlert.appendChild(text);
    divAlert.className = "companyAlert";

    detailTabs.prepend(divAlert);

}
```

</details>

<details>
<summary> Через модификацию шаблона системных компонентов </summary> 

Копируем компонент в ```local/templates/.default/components/bitrix/catalog.productcard.details/```

Модификация только в данном случае только шаблона компонента. 

1.Редактируем

```/home/bitrix/www/local/templates/.default/components/bitrix/catalog.productcard.details/.default/template.php```

2.Создаем

```/home/bitrix/www/local/templates/.default/components/bitrix/catalog.productcard.details/.default/tabs/images.php```

</details>