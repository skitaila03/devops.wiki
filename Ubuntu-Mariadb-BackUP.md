# Info #
**MariaDB** include the mysqldump utility to simplify the process to create a backup of a database or system of databases. Using mysqldump is a form of logical backup, as opposed to a physical backup, which is a copy of the filesystem structure which contains your data.

## BackUP One Database ##
Backing up all of the databases at once with mysqldump may result in one large dump file. This could be take longer to complete the backup and make restoration a bit cumbersome later. Therefore, it might be more useful to stagger backups based on databases, making for possbily several smaller files. You could then backup larger databases during slower traffic times. You might also backup critical databases or ones that are changed much during slower times of the day so that you don't dimish user interaction.

### Steps for dumping manualy

1. Open Terminal
2. For dumping drupal database type

`mysqldump --user=drupal --password=password --lock-tables --databases drupal > drupal.sql`

3. For dumping civicrm database type

`mysqldump --user=civicrm --password=password --lock-tables --databases civicrm > drupal.sql`

### Steps for dumping automatically using cron
1. Open terminal
2. Create a file to hold the login credentials of the MySQL root user which will be performing the backup

* For drupal

`nano /home/ubuntu/.drupal.cnf`

>
    [client]
    user = drupal
    password = password

* For civicrm

`nano /home/ubuntu/.civicrm.cnf`

>
    [client]
    user = civicrm
    password = password

3. Restrict permissions of the file

* For drupal

`chmod 600 /home/ubuntu/.drupal.cnf`

* For civicrm

`chmod 600 /home/ubuntu/.civicrm.cnf`

4. Create sh scripts

* For drupal

`nano /home/ubuntu/drupal.sh`

* Add the following

`mkdir -p /home/ubuntu/backup/sql`


    + With Date

`mysqldump --defaults-extra-file=/home/ubuntu/.drupal.cnf -u drupal --single-transaction --quick --lock-tables --databases drupal > /home/ubuntu/backup/sql/drupal-$(date +%F).sql`

    + Without Date

`mysqldump --defaults-extra-file=/home/ubuntu/.drupal.cnf -u drupal --single-transaction --quick --lock-tables --databases drupal > /home/ubuntu/backup/sql/drupal.sql`

* For civicrm

`nano /home/ubuntu/civicrm.sh`

* Add the following

`mkdir -p /home/ubuntu/backup/sql`


    + With Date

`mysqldump --defaults-extra-file=/home/ubuntu/.civicrm.cnf -u drupal --single-transaction --quick --lock-tables --databases civicrm > /home/ubuntu/backup/sql/civicrm-$(date +%F).sql`

    + Without Date

`mysqldump --defaults-extra-file=/home/ubuntu/.civicrm.cnf -u civicrm --single-transaction --quick --lock-tables --databases civicrm > /home/ubuntu/backup/sql/civicrm.sql`

5. Give executable permissions

* For drupal

`chmod +x /home/ubuntu/drupal.sh`

* For civicrm

`chmod +x /home/ubuntu/civicrm.sh`


6. Create cron daily

* For drupal

`sudo nano /etc/cron.daily/drupal`

* For civicrm

`sudo nano /etc/cron.daily/civicrm`

7. Add the following

* For drupal

`0 1 * * * /home/ubuntu/drupal.sh` 

* For civicrm

`0 1 * * * /home/ubuntu/civicrm.sh` 

8. Done

* Your databases will be dumped automaticaly everyday at 1 am

*** 

Sources

[Linode](https://www.linode.com/docs/databases/mysql/use-mysqldump-to-back-up-mysql-or-mariadb/)

[MariaDB](https://mariadb.com/kb/en/library/making-backups-with-mysqldump/)

[MysqlServerTeam](https://mysqlserverteam.com/creating-and-restoring-database-backups-with-mysqldump-and-mysql-enterprise-backup-part-1-of-2/)

[TheGeekStuff](https://www.thegeekstuff.com/2008/09/backup-and-restore-mysql-database-using-mysqldump/)