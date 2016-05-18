RDBMS would contain all the user information and traffic logs needed for project to function. Currently only MySQL is supported.

Installation is trivial:
1. Install server:  
`$ sudo apt-get install mysql-server`  
You would have to think up a root password.

1. For setup convenience let's change the `/etc/mysql/my.cnf` config file in order the service to listen to localnet adapter:  
`bind-address = <server's localnet address>`  
You would have to change it to `127.0.0.1` once the setup is over and everything is up and running.

1. For now let's allow root to connect to service remotely:  
`$ mysql -uroot -p<root password>`  
`mysql> GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<root password>' WITH GRANT OPTION;`  
`mysql> FLUSH PRIVILEGES;`  
`mysql> exit`