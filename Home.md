Welcome to the SynoTcl wiki!

# Solving common errors
## When I try to load the MySQL package I get the following error message:
```
% package require tdbc::mysql
couldn't load file "libmysql.so.15": libmysql_server_init.so.15: cannot open shared object file: No such file or directory
```
This error is caused by Tcl when it cannot find the mysql library (.so) file. To solve this, install the MariaDB Synology package and add a symlink in `/usr/local/lib` so the `tclsh` executable can find the library:
```
sudo ln -s /var/packages/MariaDB10/target/usr/local/mariadb10/lib/libmariadb.so.3 /usr/local/lib/libmysqlclient.so

```

## When I try to load the ODBC package I get the following error message:
```
% package require tdbc::odbc
couldn't load file "libodbc.so": libodbc.so: cannot open shared object file: No such file or directory
```
You'll need to install an ODBC package. This error is caused by Tcl when it cannot load the oidbc library (.so) file. [iODBC](www.iodbc.org) or [UnixODBC](www.unixodbc.org) should work, but as far as I know no one has yet created a package for these. Try compiling one, or try adding the package to the SynoCommunity repository.