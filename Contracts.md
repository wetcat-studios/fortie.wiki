* #### List all contracts

```php
$contracts = $fortie->contracts()->all();
```

#### Retrieve a contract

```php
$contract = $fortie->contracts()->find(203);
```

#### Create a contract

"CustomerNumber": "1",
    "InvoiceRows": [
      {
        "ArticleNumber": "11",
        "DeliveredQuantity": 1000
      }
    ],
    "PeriodEnd": "2014-05-31",
    "PeriodStart": "2014-05-01"
```php
$params = [
  'InvoiceRows' => [
    [
      'DeliveredQuantity' => '10.00',
      'ArticleNumber'     => '66892',
    ]
  ],
  'CustomerNumber' => '100',
];
$invoice = $fortie->invoices()->create($params);
```

#### Update an invoice

```php
$params = [
  'Freight' => '99'
];
$invoice = $fortie->invoices()->update('100', $params);
```

#### Bookkeep an invoice

Bookkeeps an invoice.

```php
$fortie->invoices()->bookkeep('100');
```

#### Cancel an invoice

Cancels an invoice.

```php
$fortie->invoices()->cancel('100');
```

#### Credit an invoice

Creates a credit invoice from the provided invoice. The created credit invoice will be referenced in the property CreditInvoiceReference.

```php
$fortie->invoices()->credit('100');
```

#### Email an invoice

Sends an e-mail to the customer with an attached PDF document of the invoice. You can use the properties in the EmailInformation to customize the e-mail message on each invoice.

```php
$fortie->invoices()->email('100');
```

#### Print an invoice

This action returns a PDF document with the current template that is used by the specific document. Note that this action also sets the property Sent as true.

```php
$fortie->invoices()->write('100');
```

#### Print a reminder invoice

This action returns a PDF document with the current reminder template that is used by the specific document. Note that this action also sets the property Sent as true.

```php
$fortie->invoices()->reminder('100');
```

#### External print the invoice

This action is used to set the field Sent as true from an external system without generating a PDF.

```php
$fortie->invoices()->external('100');
```

#### Preview an invoice

This action returns a PDF document with the current template that is used by the specific document. Apart from the action print, this action doesn’t set the property Sent as true.

```php
$fortie->invoices()->preview('100');
```
