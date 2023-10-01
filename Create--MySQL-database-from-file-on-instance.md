1. Install MySQL server:
```
sudo apt update
sudo apt install mysql-server
```
2. Open up the MySQL prompt:
```
sudo mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
mysql> exit
```
3. Create data base from:
```
 mysql -u root -p

```
Enter the root password.


4. Create database:
```
mysql> CREATE DATABASE cook_book;
```
The result could check sending query:
```
mysql> show databases;
```
5. Create database from file:
```
mysql -u DatabaseUser -p DatabaseName < BackupDatabase.sql
```
