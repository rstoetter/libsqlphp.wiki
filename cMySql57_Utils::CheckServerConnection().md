Method CheckServerConnection( )
-----
```
 public  static   integer rstoetter\libsqlphp\cMySql57_Utils::CheckServerConnection(string $host, string $account, string $password)
```
* Namespace : rstoetter\libsqlphp
* Class name: [cMySql57_Utils](rstoetter-libsqlphp-cMySql57_Utils)
* This method is defined by [rstoetter\libsqlphp\cMySql57_Utils](rstoetter-libsqlphp-cMySql57_Utils)

The method CheckServerConnection tests the server connection

Example:



#### Arguments
* $host **string** - &lt;p&gt;the name of the host&lt;/p&gt;
* $account **string** - &lt;p&gt;the name of the user&lt;/p&gt;
* $password **string** - &lt;p&gt;the password of the user&lt;/p&gt;


#### Returns
    integer a bit mask


See also
----------


- [[cMySql57_Utils::MASK_SERVER_ALIVE]]
- [[cMySql57_Utils::MASK_SERVER_AVAILABLE]]
- [[cMySql57_Utils::MASK_SERVER_CONNECTED]]
- [[cMySql57_Utils::MASK_SERVER_LOGIN_SUCCESSFUL]]
- [[cMySql57_Utils::MASK_SERVER_OKAY]]
