#### List all suppliers

```php
$suppliers = $fortie->suppliers()->all();
```

#### Retrieve a supplier

```php
$supplier = $fortie->suppliers()->find(6);
```

#### Create a supplier

```php
$params = [
  'Name' => 'Taxi AB',
];
$supplier = $fortie->suppliers()->create($params);
```

#### Update a supplier

```php
$params = [
  'Active' => false,
];
$supplier = $fortie->suppliers()->update(6, $params);
```
