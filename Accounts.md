#### List all accounts

```php
$accounts = $fortie->accounts()->all();
```

#### Retrieve an account

```php
$account = $fortie->accounts()->find(6666);
```

#### Create an account

```php
$params = [
  'Number'      => 6666,
  'Description' => 'Goodwill'
];
$account = $fortie->accounts()->create($params);
```

#### Update an account

```php
$params = [
  'Description' => 'Goodwill uppdaterad'
];
$account = $fortie->accounts()->update(6666, $params);
```
