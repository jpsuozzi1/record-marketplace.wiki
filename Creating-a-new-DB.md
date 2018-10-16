**1.** Remove old DB (cs4501/db)

**2.** Create new one

`mkdir ~/cs4501/db`

`docker run --name mysql -d -e MYSQL\_ROOT\_PASSWORD='$3cureUS' -v ~/cs4501/db:/var/lib/mysql  mysql:5.7.14`

**3a.** Setup Mysql Cmdline 

`docker run -it --name mysql-cmdline --link mysql:db mysql:5.7.14 bash`

**or if already created**

**3b.** Attach to Mysql Cmdline

`docker attach mysql-cmdline`

**4.** Login to db

`mysql -uroot -p'$3cureUS' -h db`

**5.** Create users and tables

`create user 'www'@'%' identified by '$3cureUS';`

`create database cs4501 character set utf8;`

`grant all on cs4501.* to 'www'@'%';`

`grant all on test_cs4501.* to 'www'@'%';`  (From Project 3 for Test Databases)

**6.** Leave with Ctrl+D

This will create a new MySQL user named www and a new database named cs4501. The user www's password is '$3cureUS'. Finally, this gives www access to all tables in cs4501.

You can keep this container around for easy access to the MySQL command line.