mysql-helper provides a handful of helpful methods for fetching data associated with a row from foreign tables.

## Mapping a relationship

To map a relationship against an instance of `p810\MySQL\Model\Row`, call the `relationship()` method providing the type of relationship and table:

```php
$user->relationship('hasMany', 'posts')->map();
```

By default all columns are selected. You may change this by calling `setColumns()` on the relationship:

```php
$user->relationship('hasMany', 'posts')->setColumns(['title', 'slug']);
```

To execute the query call `map()`:

```php
$user->relationship('hasMany', 'posts')->setColumns(['title', 'slug'])->map();
```

This will add the new data to the `Row` under an index the same name as the foreign table.

## Types of relationships

There are four relationships currently supported by this library: `hasOne`, `hasMany`, `belongsToOne`, and `belongsToMany`.

### hasOne and hasMany

When we say that a row in `users` *has* one or many `posts`, we are asking for all rows in `posts` which have a matching value for the column that associates these two tables. Assuming the primary key of `users` is `user_id`, the query for a `hasOne` relationship would be written like so:

```sql
SELECT * FROM `posts` WHERE `user_id` = 1 LIMIT 1;
```

### belongsToOne

If we were to say that a row in `profiles` *belongs* to a row in `users`, we'd query the `users` table for the ID matching the column `user_id` in the aforementioned row.

```sql
SELECT * FROM `users` WHERE `user_id` = 1 LIMIT 1;
```

### belongsToMany

It's not uncommon for certain data to belong to many rows in another table. To map these types of relationships, mysql-helper uses an intermediary table (a middleman, in layman's terms) and performs two queries.

A row in `permissions` can be assigned to any number of `users`. When you tell mysql-helper that you want to map this kind of relationship it will first find all the rows in the intermediary table, based on the ID of the current row:

```sql
SELECT * FROM `permissions_to_users` WHERE `permission_id` = 1;
```

Then it will iterate over that result set to find each user that was returned:

```sql
SELECT * FROM `users` WHERE `user_id` = 15;
SELECT * FROM `users` WHERE `user_id` = 420;
// etc...
```