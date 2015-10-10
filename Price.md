#### Retrieve a list of prices in a price list

```php
$prices = $fortie->prices()->all($priceList, $articleNumber);
```

#### Retrieves a price for a specified article.

```php
$price = $fortie->prices()->article($priceList, $articleNumber, $fromQuantity);
```

#### Create a price

```php
$params = [
  'ArticleNumber' => '1',
  'FromQuantity'  => 10,
  'Price'         => 99,
  'PriceList'     => 'A',
];
$price = $fortie->prices()->create($params);
```

#### Update a price

```php
$params = [
  'Price' => 129,
];
$price = $fortie->accounts()->update($priceList, $articleNumber, $fromQuantity, $params);
```
