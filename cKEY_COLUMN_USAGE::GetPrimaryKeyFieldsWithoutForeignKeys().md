Method GetPrimaryKeyFieldsWithoutForeignKeys( )
-----
```
 public   mixed rstoetter\libsqlphp\cKEY_COLUMN_USAGE::GetPrimaryKeyFieldsWithoutForeignKeys(string $table_name, array $ary)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)
* This method is defined by [rstoetter\libsqlphp\cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)

The method GetPrimaryKeyFieldsWithoutForeignKeys returns an array of column names as strings for all fields in the table $table_name, which are primary keys and not mentioned as foreign keys

Example:



#### Arguments
* $table_name **string** - &lt;p&gt;is the name of the table to examine&lt;/p&gt;
* $ary **array** - &lt;p&gt;an array of column names as strings&lt;/p&gt;





