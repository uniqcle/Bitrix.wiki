### ```getList```

> ```getList``` через ```Символьный код API```

```php
//getList (array)
$doctorsArray = \Bitrix\Iblock\Elements\ElementApidoctorsTable::getByPrimary($value, [ //10 - ID товара, «Платье, Красная фея»
      'select' => ['ID', 'NAME', 'SPECIALIST_' => 'SPECIALIST'],
       'filter' => ['ID' => $value]
])->fetch(); //или fetchAll()

debug($doctorsArray);
```

```php
//getByPrimary (array)
$doctorsArray = \Bitrix\Iblock\Elements\ElementApidoctorsTable::getByPrimary($value, [ //10 - ID товара, «Платье, Красная фея»
      'select' => ['ID', 'NAME', 'SPECIALIST_' => 'SPECIALIST'], //MANUFACTURER и MATERIAL свойства типа «Строка»
])->fetch(); //или fetchAll()

debug($doctorsArray);
```

### ```query```

```php
use \Models\Lists\DoctorsPropertyValuesTable as DoctorsTable;

$doctor = DoctorsTable::query()
	->setSelect([
		'*',
		'ID' => 'ELEMENT.ID',
		'NAME' => 'ELEMENT.NAME',
		'PROFESSION' => 'SPECIALIST',
		'PROCEDURE' => 'CUSTOM_PROP_PROCEDURE.ELEMENT.NAME',
		'PRICE' => 'CUSTOM_PROP_PROCEDURE.PRICE'
	])
	->setFilter(['ID' => $value])
	->setOrder(['NAME' => 'desc'])
	->registerRuntimeField(
		null,
		new \Bitrix\Main\Entity\ReferenceField(
			'CUSTOM_PROP_PROCEDURE',
			\Models\Lists\DoctorsProceduresPropertyValuesTable::getEntity(),
			['=this.PROCEDURE_ID' => 'ref.IBLOCK_ELEMENT_ID']
		)
	)
	->fetch(); //fetch(), fetchAll() или fetchObject()
```