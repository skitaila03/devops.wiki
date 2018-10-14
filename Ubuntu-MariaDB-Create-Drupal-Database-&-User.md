*How to create database and user for drupal*

# Steps #
1. Open terminal
2. Login in mysql

`sudo mysql -u root -p`

2. Create database

`create database drupal`

3. Create user

CREATE USER 'drupal'@'localhost' IDENTIFIED BY 'password';

3. Give user privileges

`GRANT ALL PRIVILEGES ON * . * TO 'drupal'@'localhost';`

4. Reload all privileges

`FLUSH PRIVILEGES;`

5. Test user login

`mysql -u drupal -p`

6. Done

