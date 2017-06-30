Method GetPrimaryKey( )
-----
```
 public   mixed rstoetter\libsqlphp\cPrimaryKey::GetPrimaryKey(array $ary, boolean $add_table_names)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cPrimaryKey](rstoetter-libsqlphp-cPrimaryKey)
* This method is defined by [rstoetter\libsqlphp\cPrimaryKey](rstoetter-libsqlphp-cPrimaryKey)

The method GetPrimaryKey( ) returns an array of the keys for the primary key.

The returned array consits of the field names and the data part is null. ie: ( (f1, NULL), ( f2, NULL ) usw. )

Example:



#### Arguments
* $ary **array** - &lt;p&gt;the returned array&lt;/p&gt;
* $add_table_names **boolean** - &lt;p&gt;if true, then the table name is added to the field names. Defaults to false.&lt;/p&gt;



See also
----------


- [[cPrimaryKey::GetValuesField()]]
