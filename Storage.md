## H2Portbale

H2Portable is a local database and does not require an extra installation like MySQL.

```yml
Database:
  dialectName: 'H2Portable'
  DatabaseName: 'ColoredPrefix'
  Host: 'localhost' #You can ignore it
  Port: 3306 #You can ignore it
  User: 'root' #You can ignore it
  Password: 'Test123' #You can ignore it
  useSSL: false #You can ignore it
  ```

___

## MySQL/MariaDB

You need a MySQL connection if you want to save and activate prefixes across servers.

```yml
Database:
  dialectName: 'MySQL'
  DatabaseName: 'ColoredPrefix'
  Host: 'localhost'
  Port: 3306
  User: 'root'
  Password: 'Test123'
  useSSL: false
  ```