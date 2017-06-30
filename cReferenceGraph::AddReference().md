Method AddReference( )
-----
```
 protected   integer rstoetter\libsqlphp\cReferenceGraph::AddReference(\rstoetter\libsqlphp\cKEY_COLUMN_USAGE_Entry $obj)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cReferenceGraph](rstoetter-libsqlphp-cReferenceGraph)
* This method is defined by [rstoetter\libsqlphp\cReferenceGraph](rstoetter-libsqlphp-cReferenceGraph)

The method AddReference( ) adds a reference of object $obj to the managed references
If there is such a refernce still in the container, then the new reference will not be added

Example:



#### Arguments
* $obj **[rstoetter\libsqlphp\cKEY_COLUMN_USAGE_Entry](rstoetter-libsqlphp-cKEY_COLUMN_USAGE_Entry)** - &lt;p&gt;the object to be added to the references&lt;/p&gt;


#### Returns
    integer -1 or the index of the reference with the table name $table_name




