```sql
ALTER TABLE database.table_name
  ADD INDEX (sid),
  ADD INDEX (eid),
  ADD INDEX (user_id),
  ADD INDEX (comment_id);
```

```php
$x->alter_tabble('database.table_name')
  ->add_index('sid')
  ->add_index('eid')
  ->add_index('user_id')
  ->add_index('comment_id');
```