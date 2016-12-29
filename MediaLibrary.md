# Backup
Making a backup of the MediaLibrary database can be done via the following command:

    /usr/local/mysql/bin/mysqldump --defaults-file=/usr/local/mysql/my-mariadb.cnf -u <user> -p<password> <database> > <backup file>

- User: root
- Password: qnapqnap
- Database: s0n (n starts at 0 and is incremented by 1 every time you rebuild the database via the QNAP control panel)
- Backup file: filename of backup file

Example:

    /usr/local/mysql/bin/mysqldump --defaults-file=/usr/local/mysql/my-mariadb.cnf -u root -pqnapqnap s01 > backup_s01_20161229.sql

# Restore
Restoring a backup goes in a similar way:

    /usr/local/mysql/bin/mysql --defaults-file=/usr/local/mysql/my-mariadb.cnf -u <user> -p<password> -D<database> < <backup file>


