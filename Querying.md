Queries can be performed by calling methods on an instance of `p810\MySQL\Connection`. The returned value is a subclass of `p810\MySQL\Query\Statement`, and can be chained with supported clauses.

When your query is written, you may call `execute()` to perform it. Select statements will return an empty array if the query failed or returned no results, or a list of instances of `p810\MySQL\Model\Row`. All other statements currently return the number of rows affected by the query.

## Statements

### Select

```php
$db->select('*', 'users'); // SELECT * FROM `users`
$db->select(['username', 'password'], 'users'); // SELECT `username`, `password` FROM `users`
```

#### Conditionally finding rows

```php
$db->select('username', 'users')->where('user_id', '>', 1); // SELECT `username` FROM `users` WHERE `user_id` > 1;
```

#### Ordering results

Available ordering methods are `orderAsc()` and `orderDesc()` for ascending and descending respectively.

```php
$db->select('*', 'users')->orderAsc('user_id'); // SELECT * FROM `users` ORDER BY `user_id` ASC;
```

#### Limiting results

```php
$db->select('*', 'users')->limit(50); // SELECT * FROM `users` LIMIT 50;
```

## Update

```php
$db->update('users', ['username' => 'Payton'])->where('username', 'NotPayton'); // UPDATE `users` SET `username` = 'Payton' WHERE `username` = 'NotPayton'
```