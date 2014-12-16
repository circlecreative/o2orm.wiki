These functions let you fetch table information.

## O2ORM::$db->table->lists();
---
Returns an array containing the names of all the tables in the database you are currently connected to. Example:
```
$tables = O2ORM::$db->table->lists();

foreach ($tables as $table)
{
   echo $table;
}
```

## O2ORM::$db->table->exists('table_name');
---
Sometimes it's helpful to know whether a particular table exists before running an operation on it. Returns a boolean TRUE/FALSE. Usage example:
```
if (O2ORM::$db->table->exists('table_name'))
{
   // some code...
}
```

## O2ORM::$db->table->metadata('table_name');
---
This tools gives you complete information about the table, such as: fields, primary keys, indexes and etc.