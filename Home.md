Prerequisites : 

1: Get IP address of all the servers going to be used either as Master or Slave.

2: Get root access on all the servers going to be used either as Master or Slave.

3: All servers database going to be used either as Master or Slave should be in sync. Please use below mentioned query to confirm databases size on each server before proceeding.

SELECT table_schema AS "Database", ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)" FROM information_schema.TABLES GROUP BY table_schema order by 2 desc;

4: Steps specified for Master should be run first before running the steps specified for Slave/Slaves.

5: InnoDB settings  in /etc/my.cnf  should be same on all servers.

6: All parameters in /etc/my.cnf should be same on all servers.

7: WSREP cluster settings in /etc/my.cnf should be commented on all servers.

8: As a precautionary measure take a dump of the database.

*** Current steps are for the scenario when replication is being set up for one master and two slaves.

Below servers and their IP addresses which will be used across this document. Please change the IP addresses accordingly.

server1_name > 10.0.***.*** (IP address of Master Server) > Master

server2_name > 10.0.***.*** (IP address of Slave1 Server) > Slave1

server3_name > 10.0.***.*** (IP address of Slave2 Server) > Slave2

# On Master Server

1: Run the following commands to set up the MySQL user, updatng the entries in brackets with strings or values and IP addresses that you want to use with your setup.

mysql -u root -p (log into MySQL)

*** After logging to mysql as root create as many users on Master Sever as the number of Slaves by changing IP addresses of each Slave Server.

*** For Slave1

mysql> CREATE USER 'replication'@'10.0.***.*** (IP address of Slave1 Server) ' IDENTIFIED BY 'repl_pass';

mysql> grant replication slave on *.* TO 'replication'@'10.0.***.*** (IP address of Slave1 Server)' identified by 'repl_pass';

 

*** For Slave2

mysql> CREATE USER 'replication'@'10.0.***.*** (IP address of Slave2 Server)' IDENTIFIED BY 'repl_pass';

mysql> grant replication slave on *.* TO 'replication'@'10.0.***.*** (IP address of Slave2 Server)' identified by 'repl_pass';

 

mysql> flush privileges;

mysql> quit

 

2: Stop MySQL DB before updating the /etc/my.cnf file.

/etc/init.d/mysql stop

3: Edit the /etc/my.cnf file and add the following entries:

[mysqld]

bind-address =  10.0.***.*** (IP address of Master Server) #master_ip

server-id = 1

log-bin = /data/mysql/mysql-bin.log

binlog-format = row

innodb_flush_log_at_trx_commit=1

sync_binlog=1

4: After you have finished updating the /etc/my.cnf file, restart the MySQL service.

/etc/init.d/mysql start

5: Use the following command to ensure that nothing can write to the master database during a database dump. 

*** Also note the filename and position of the binary log because you will need these values to complete the replication configuration on slave server/servers.

mysql -u root -p (log into MySQL)

mysql> FLUSH TABLES WITH READ LOCK;

*** Most important data will be given by the below mentioned query. File and Position will change according to the Master Server. Please change accordingly.

mysql> SHOW MASTER STATUS;

+------------------+----------+--------------+------------------+-------------------+

| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |

+------------------+----------+--------------+------------------+-------------------+

| mysql-bin.****** |      *** |              |                  |                   |

+------------------+----------+--------------+------------------+-------------------+

*** Optional Step

6: If Required Perform a database dump by using mysqldump as follows. list all the databases barring mysql and information_schema:

mysqldump -u root -p --all-databases --skip-lock-tables > /root/db_dump.sql

7: Aftre the database dump has completed, lift the read lock from the master (Master Server):

mysql -u root -p (log into MySQL)

mysql> UNLOCK TABLES;

8: Copy the database dump file to the slave server so that it can be restored if required.

scp /root/db_dump.sql slave_ip:/root/

 

# On Slave1 Server

1: Before updating the /etc/my.cnf file, stop the MySQL service.

/etc/init.d/mysql stop

2: On Slave1 Server, edit the /etc/my.cnf file and add the following entries:

bind-address = 10.0.***.*** (IP address of Slave1 Server) #slave_ip

server-id = 2

relay-log = /var/lib/mysql/slave-relay.log

relay-log-index = /var/lib/mysql/slave-relay-log.index

read-only = 1

3: After you have finished updating the /etc/my.cnf file, restart the MySQL service.

/etc/init.d/mysql start

4: Complete the slave replication steps for Slave1 by running below commands. Please use MASTER_LOG_FILE='mysql-bin.******' and MASTER_LOG_POS=*** which was obtained on Master Server by running SHOW MASTER STATUS command.

mysql -u root -p (log into MySQL)

mysql> STOP SLAVE;

mysql> CHANGE MASTER TO MASTER_HOST= '10.0.***.*** (IP address of Master Server)',

MASTER_USER='replication',

MASTER_PASSWORD='repl_pass',

MASTER_LOG_FILE='mysql-bin.******',

MASTER_LOG_POS=***;

mysql> START SLAVE;

mysql> SHOW SLAVE STATUS\G

*** If setup correctly Slave_IO_Running: Yes and Slave_SQL_Running: Yes will be seen when SHOW SLAVE STATUS\G command is executed. If they are not Yes then replication has not been setup properly.

 

# On Slave2 Server

1: Before updating the /etc/my.cnf file, stop the MySQL service.

/etc/init.d/mysql stop

2: On Slave1 Server, edit the /etc/my.cnf file and add the following entries:

bind-address = 10.0.***.*** (IP address of Slave2 Server) #slave_ip

server-id = 3

relay-log = /var/lib/mysql/slave-relay.log

relay-log-index = /var/lib/mysql/slave-relay-log.index

read-only = 1

3: After you have finished updating the /etc/my.cnf file, restart the MySQL service.

/etc/init.d/mysql start

4: Complete the slave replication steps for Slave2 by running below commands. Please use MASTER_LOG_FILE='mysql-bin.******' and MASTER_LOG_POS=*** which was obtained on Master Server by running SHOW MASTER STATUS command.

mysql -u root -p (log into MySQL)

mysql> STOP SLAVE;

mysql> CHANGE MASTER TO MASTER_HOST= '10.0.***.*** (IP address of Master Server)',

MASTER_USER='replication',

MASTER_PASSWORD='repl_pass',

MASTER_LOG_FILE='mysql-bin.******',

MASTER_LOG_POS=***;

mysql> START SLAVE;

mysql> SHOW SLAVE STATUS\G

*** If setup correctly Slave_IO_Running: Yes and Slave_SQL_Running: Yes will be seen when SHOW SLAVE STATUS\G command is executed. If they are not Yes then replication has not been setup properly.

# On Haproxy (If using HaProxy to connect to Database)

*** Comment  below line in Haproxy setting which is related to cluster setting and it is not required.

# check port 9200 inter 12000 rise 3 fall 3 maxconn 4000

*** Potential services should be restarted.
