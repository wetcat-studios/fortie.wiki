#### List all articles

```php
$articles = $fortie->articles()->all();
```

#### Retrieve an article with an ID of 1

```php
$articles = $fortie->articles()->find(1);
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