Method GetSourceFieldname( )
-----
```
 public   string rstoetter\libsqlphp\cKEY_COLUMN_USAGE::GetSourceFieldname(string $source_tablename, string $target_tablename, string $target_fieldname)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)
* This method is defined by [rstoetter\libsqlphp\cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)

The method GetSourceFieldname( ) returns the field name which is referenced by the foreign table $target_tablename and the foreign field $target_fieldname

Example:



#### Arguments
* $source_tablename **string** - &lt;p&gt;is the name of the table&lt;/p&gt;
* $target_tablename **string** - &lt;p&gt;is the name of the referenced table&lt;/p&gt;
* $target_fieldname **string** - &lt;p&gt;is the name of the referenced field&lt;/p&gt;


#### Returns
    string the field name or an empty string




