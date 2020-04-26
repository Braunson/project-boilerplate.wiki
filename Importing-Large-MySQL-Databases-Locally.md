The production database as of writing this is just over 3 GB. Importing this via PHPMyAdmin isn't ideal so instead we can use MySQL's `source` command. These are the commands you would want to use, adjusting your source path and filename to your location and file of your production database dump.

```
mysql -u root -p

--Set network buffer length to a large byte number
set global net_buffer_length=1000000;

--Set maximum allowed packet size to a large byte number
set global max_allowed_packet=1000000000;

--Disable foreign key checking to avoid delays,errors and unwanted behaviour
SET foreign_key_checks = 0;

--Select the database you want to import into..
USE homestead;

--Import your sql dump file
source /home/vagrant/code/mysqldump.sql;

--Remember to enable foreign key checks when procedure is complete!
SET foreign_key_checks = 1;
```

Using these commands the import will take 1-2 mins vs much longer.

[Taken from this source](https://stackoverflow.com/a/22155778/610880).

---

## Alternative Methods

You may use this for smaller databases as a one liner.

`mysql your_database < database.sql --default-character-set=utf8mb4 --force`

This assumes you are in the ~/code project folder and have added database.sql backup in this folder.