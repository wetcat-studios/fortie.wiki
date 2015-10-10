#### List all vouchers

```php
$vouchers = $fortie->vouchers()->all();
```

#### Retrieve all vouchers in a series

```php
$vouchers = $fortie->vouchers()->series($sublist, $series);
```

#### Retrieve a voucher

```php
$voucher = $fortie->vouchers()->find($series, $number);
```

#### Create a voucher

```php
$params = [
  'Description'     => 'Example transaction',
  'VoucherSeries'   => 'A',
  'TransactionDate' => '2015-02-01',
  'VoucherRows'     => [
    [
      'Description' => 'Företagskonto / checkkonto / affärskonto',
      'Debit'       => '1500',
      'Account'     => '1930',
      'Credit'      => '0',
    ],
    [
      'Description' => 'Kassa',
      'Debit'       => '0',
      'Account'     => '1910',
      'Credit'      => '1500',
    ]
  ]
];
$voucher = $fortie->vouchers()->create($params);
```
