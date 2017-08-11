Welcome to the SynoTcl wiki!

# Solving common errors
* When I try to load the MySQL driver I get the following error message:
```
% package require tdbc::mysql
couldn't load file "libmysql_server_init.so.15": libmysql_server_init.so.15: cannot open shared object file: No such file or directory
```
You'll need to install the MariaDB (or MySQL) package. This error is caused by Tcl when it cannot load the mysql library (.so) file.

* When I try to load the MySQL driver I get the following error message:
```
% package require tdbc::odbc
couldn't load file "libodbc.so": libodbc.so: cannot open shared object file: No such file or directory
```
You'll need to install an ODBC package. This error is caused by Tcl when it cannot load the oidbc library (.so) file.
