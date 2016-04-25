## mysql transactions
* Only InnoDB (and BDB) storage engines [support transactions](https://dev.mysql.com/doc/refman/5.0/en/ansi-diff-transactions.html). In transactional terms, MyISAM tables effectively always operate in `autocommit = 1` mode.
* for DDL (data definition language) statements transactions [don't even work](https://wiki.postgresql.org/wiki/Transactional_DDL_in_PostgreSQL:_A_Competitive_Analysis) until MySQL 5.5. And you still have to turn off `autocommit`!
* how [transactions work](https://dev.mysql.com/doc/refman/5.5/en/commit.html) (`autocommit` is a session variable and must be set for each session) 
* some statements do [implicit commits](https://dev.mysql.com/doc/refman/5.5/en/implicit-commit.html)