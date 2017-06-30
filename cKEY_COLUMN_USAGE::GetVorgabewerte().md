Method GetVorgabewerte( )
-----
```
 public   array rstoetter\libsqlphp\cKEY_COLUMN_USAGE::GetVorgabewerte(string $tablename, string $target_tablename)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)
* This method is defined by [rstoetter\libsqlphp\cKEY_COLUMN_USAGE](rstoetter-libsqlphp-cKEY_COLUMN_USAGE)

The method GetVorgabewerte( ) returns an array with the specified values for a source table and its target table

array structure:
Array( $tablename, $target_tablename, ArraySourceColumns, ArrayTargetColumns, ArrayNullValues );
( tablename, targettablename, (f6,f7) (f1,f2), (NULL, NULL) )
 also Tabellenname, Zieltabellenname, Felder der Tabelle, Felder der Zieltabelle, genulltes Feld für die Daten

Example:



#### Arguments
* $tablename **string** - &lt;p&gt;is the name of the table&lt;/p&gt;
* $target_tablename **string** - &lt;p&gt;is the name of the referenced table&lt;/p&gt;


#### Returns
    array the resulting array




