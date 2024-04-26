### ```query```

```php
$doctorsObject = \Bitrix\Iblock\Elements\ElementApidoctorsTable::query()
    ->setSelect([
            '*',
            'NAME',
    ])
	->setFilter(['ID' => $value])
    ->setOrder(['NAME' => 'desc'])
    ->fetchObject();

debug($doctorsObject->getName());
```


### ```query``` для Custom Table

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