#### List all projects

```php
$projects = $fortie->projects()->all();
```

#### Retrieve a project

```php
$project = $fortie->projects()->find(5);
```

#### Create a project

```php
$params = [
  'Description' => 'Projekt',
  'Status'      => 'ONGOING',
];
$project = $fortie->projects()->create($params);
```

#### Update a project

```php
$params = [
  'Description' => 'Projekt',
  'Status'      => 'ONGOING',
  'StartDate'   => '2014-02-28',
];
$project = $fortie->projects()->update(13, $params);
```
