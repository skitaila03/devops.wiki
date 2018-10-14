*How to create database and user for civicrm*

# Steps #
1. Open terminal
2. Login in mysql

`sudo mysql -u root -p`

2. Create database

`create database civicrm`

3. Create user

CREATE USER 'civicrm'@'localhost' IDENTIFIED BY 'password';

3. Give user privileges

`GRANT ALL PRIVILEGES ON * . * TO 'civicrm'@'localhost';`

4. Reload all privileges

`FLUSH PRIVILEGES;`

5. Test user login

`mysql -u civicrm -p`

6. Done

