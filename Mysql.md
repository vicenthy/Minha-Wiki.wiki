### Export e import all databases Mysql


**Export:**

mysqldump -u root -p --all-databases > alldb.sql <br />
mysqldump -u root -p --opt --all-databases > alldb.sql <br />
mysqldump -u root -p --all-databases --skip-lock-tables > alldb.sql <br />


**Import:**

mysql -u root -p < alldb.sql

[More Detail](https://dev.mysql.com/doc/refman/5.5/en/mysqldump.html)