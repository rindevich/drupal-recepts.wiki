`use Drupal\field\Entity\FieldStorageConfig;`
`use Drupal\field\Entity\FieldConfig;`

`// Deleting field storage.`
`FieldStorageConfig::loadByName('entity_type', 'field_name')->delete();`

`// Deleting field.`
`FieldConfig::loadByName('entity_type', 'bundle', 'field_name')->delete();`