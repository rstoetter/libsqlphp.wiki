Method GetReferencingTables( )
-----
```
 public   array rstoetter\libsqlphp\cReferenceGraph::GetReferencingTables(string $table_name)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cReferenceGraph](rstoetter-libsqlphp-cReferenceGraph)
* This method is defined by [rstoetter\libsqlphp\cReferenceGraph](rstoetter-libsqlphp-cReferenceGraph)

The method GetReferencingTables returns all table names, which refer to the table $table_name

Example:



#### Arguments
* $table_name **string** - &lt;p&gt;the name of the table to examine&lt;/p&gt;


#### Returns
    array an array with all table objects of type cKEY_COLUMN_USAGE_Entry, which refer to the table $table_name




