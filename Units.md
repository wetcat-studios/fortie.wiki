#### List all units

```php
$units = $fortie->units()->all();
```

#### Retrieve a unit

```php
$unit = $fortie->units()->find('m');
```

#### Create a unit

```php
$params = [
  'Code'        => 'm',
  'Description' => 'meter',
];
$unit = $fortie->units()->create($params);
```

#### Update a unit

```php
$params = [
  'Code'        => 'm',
  'Description' => 'Meter',
];
$unit = $fortie->units()->update('m', $params);
```

#### Delete a unit

Not implemented yet.