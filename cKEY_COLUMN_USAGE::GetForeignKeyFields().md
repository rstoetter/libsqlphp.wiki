Method GetForeignKeyFields( )
-----
```
 public   mixed rstoetter\libsqlphp\cKEY_COLUMN_USAGE::GetForeignKeyFields(string $table_name, array $ary, boolean $verwende_nur_pk)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)
* This method is defined by [rstoetter\libsqlphp\cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)

The method GetForeignKeyFields returns an array of column names as strings for all fields in the table $table_name, which mentioned as foreign keys

Example:



#### Arguments
* $table_name **string** - &lt;p&gt;is the name of the table to examine&lt;/p&gt;
* $ary **array** - &lt;p&gt;an array of column names as strings&lt;/p&gt;
* $verwende_nur_pk **boolean** - &lt;p&gt;if true, then only fields are collected, which are primary keys, too. Defaults to false.&lt;/p&gt;





