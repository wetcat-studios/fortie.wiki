#### List all prices in pricelist

```php
$prices = $fortie->priceLists()->all($priceList, $articleNumber);
```

#### Retrives a price for a specified article.

```php
$price = $fortie->priceLists()->article($priceList, $articleNumber, $fromQuantity);
```

#### Create a price list

```php
$params = [
  'Code'        => 'AB',
  'Description' => 'Prislista AB',
  'Comments'    => 'En prislista för privatpersoner',
  'PreSelected' => false,
];
$account = $fortie->priceLists()->create($params);
```

#### Update a price list

```php
$params = [
  'Code'        => 'A',
  'Description' => 'Prislista A',
];
$account = $fortie->priceLists()->update('AB', $params);
```
