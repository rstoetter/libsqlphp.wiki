Method GetPrimaryKeyFields_2( )
-----
```
 public   mixed rstoetter\libsqlphp\cKEY_COLUMN_USAGE::GetPrimaryKeyFields_2(string $tablename, array $a_ret)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)
* This method is defined by [rstoetter\libsqlphp\cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)

The method GetPrimaryKeyFields_2( ) returns the primary key of $table_name as an arry

Returns an array of the database table fields of the primary key of the table $tablename
the NULL-fields are not used and can later be filled with values
=&gt; $a_ret = ( (f1, NULL), (f2, NULL), (f3, NULL)   )


Example:



#### Arguments
* $tablename **string** - &lt;p&gt;the name of the table&lt;/p&gt;
* $a_ret **array** - &lt;p&gt;the primary key as array&lt;/p&gt;





