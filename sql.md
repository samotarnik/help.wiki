## standard queries
cmd | desc
----|----
`select count(*) from assets;` | count for assets table
`select * from assets limit 20 offset 100;` |	(pretty) standard select
`select * from assets limit 100,20;` | previous select, even shorter
``select * from `tablename`;`` | use backticks if the tablename is a reserved word (e.g. "references")
`show columns in assets;` | show schema for the assets table


## mysql
### admin
cmd | desc
----|----
`select database();` | show currently selected database
`select * from mysql.user;` | show all users
`create database kekec_production character set utf8 collate utf8_general_ci;` | pretty standard create
`mysql -u kekec -p -h localhost kekec_production < kekec.dump` | pretty standard import of a dump
`create user 'kekec'@'localhost' identified by 'amazingpass';`  | create a user
`show create database/table blabla;` | shows how db/table was created (charset & collation)
``SELECT TABLE_NAME, TABLE_ROWS FROM `information_schema`.`tables` WHERE `table_schema` = 'kekec_production';`` |	shows row count for all db tables
`$ mysql -u USER -pPASS -e 'show tables in kekec_production;'` | execute from command line (notice the lack of space in password)


### mysqldump