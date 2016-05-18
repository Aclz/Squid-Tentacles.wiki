RDBMS would contain all the user information and traffic logs needed for project to function. Currently only MySQL is supported.

Installation is trivial:  

1. Install MySQL daemon:  
`$ sudo apt-get install mysql-server`  
You would have to think up a root password.

1. For setup convenience let's change the `/etc/mysql/my.cnf` config file's `bind-address` parameter in order the service to listen to localnet adapter:  
`bind-address = <server's localnet address>`  
You would have to change it to `127.0.0.1` once the setup is over and everything is up and running.

1. To apply changes the service has to be restarted:  
`sudo service mysql restart`

1. For now let's allow root to connect to service remotely:  
`$ mysql -uroot -p<root password>`  
`mysql> GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<root password>' WITH GRANT OPTION;`  
`mysql> FLUSH PRIVILEGES;`  
`mysql> exit`

1. Now we should create a database with its internal structure and insert some predefined values. One can do it either via favourite GUI tool, or running script files from console mysql utility mentioned above. All the necessary SQL-scripts can be found under `/usr/local/bin/tentacles/sql` location.

1. After database creation it is time to install an appropriate mysql connector for python. My choice is PyMySQL:  
`$ /usr/local/bin/tentacles/python2/bin/pip install PyMySQL`