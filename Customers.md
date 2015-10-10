#### List all customers

```php
$customers = $fortie->customers()->all();
```

#### Retrieve a customer

```php
$customer = $fortie->customers()->find(102);
```

#### Create a customer

```php
$params = [
  'Name' => 'Klara Norström',
];
$customer = $fortie->customers()->create($params);
```

#### Update a customer

```php
$params = [
  'Name' => 'Klara Norström Uppdaterad',
];
$customer = $fortie->customers()->update(115, $params);
```

#### Delete a customer

Not implemented yet.