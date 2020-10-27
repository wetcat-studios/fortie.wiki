#### List all articles

```php
$articles = $fortie->articles()->all();
```

#### Retrieve an article

```php
$articles = $fortie->articles()->all();
```

#### Create an article

```php
$params = [
  'Description'   => 'Extra förpackning',
  'ArticleNumber' => 'FRPPLUS',
];
$article = $fortie->articles()->create($params);
```

#### Update an article

```php
$params = [
  'ArticleNumber' => 'FRPPLUS',
  'Description'   => 'Extra förpackning, uppdaterad',
];
$article = $fortie->articles()->update('FRPPLUS', $params);
```

#### Delete an article

Not implemented yet.