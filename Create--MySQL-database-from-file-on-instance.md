### To create database server on instance follow the steps:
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
mysql -u root -p cook_book < /home/ubuntu/pet_project/db/cook_book_db.sql
```
Enter the password.
Check results could in this way:
```
mysql -u root -p
mysql> show databases;
mysql> use cook_book;
mysql> show tables;

```

### Additionaly. To export database to file:
```
mysqldump -u DatabaseUser -p DatabaseName > BackupDatabase.sql
```
