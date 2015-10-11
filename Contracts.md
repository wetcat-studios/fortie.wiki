* #### List all contracts

```php
$contracts = $fortie->contracts()->all();
```

#### Retrieve a contract

```php
$contract = $fortie->contracts()->find(203);
```

#### Create a contract

```php
$params = [
  'CustomerNumber' => '1',
  'InvoiceRows'    => [
    [
      'ArticleNumber'     => '11',
      'DeliveredQuantity' => 1000,
    ]
  ],
  'PeriodEnd'      => '2014-05-31',
  'PeriodStart'    => '2014-05-01',
];
$contract = $fortie->contracts()->create($params);
```

#### Update a contract

```php
$params = [
  'InvoiceRows'    => [
    [
      'ArticleNumber'     => '11',
      'DeliveredQuantity' => 2000,
    ]
  ],
];
$contract = $fortie->contracts()->update(2, $params);
```

#### Finish a contract

Set a contract as finished.

```php
$fortie->contracts()->finish(2);
```

#### Create an invoice

Create invoice from contract.

```php
$fortie->contracts()->createinvoice(2);
```

#### Increate invoice count

Increases the invoice count without creating an invoice.

```php
$fortie->contracts()->increaseinvoicecount('100');
```