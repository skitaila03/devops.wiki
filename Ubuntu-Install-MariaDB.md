# Info #
**MariaDB** is a community-developed fork of the MySQL relational database management system intended to remain free under the GNU GPL. Development is led by some of the original developers of MySQL, who forked it due to concerns over its acquisition by Oracle Corporation. Contributors are required to share their copyright with the MariaDB Foundation.

### Steps
1. Open terminal
2. Update local package index 

`sudo apt-get update`

3. Install mariadb via apt-get

`sudo apt-get install mariadb-server mariadb-client`

4. Secure the installation of MariaDB server.

`sudo mysql_secure_installation`

Enter current password for root (enter for none): <Enter>

Set root password? [Y/n]: **Y**

New password: <MariaDB-password>

Re-enter new password: <MariaDB-root-password>

Remove anonymous users? [Y/n]: **Y**

Disallow root login remotely? [Y/n]: **Y**

Remove test database and access to it? [Y/n]: **Y**

Reload privilege tables now? [Y/n]: **Y**

5. Check mariadb version

`sudo mysql --version`

mysql  Ver 15.1 Distrib 10.0.36-MariaDB, for debian-linux-gnu (x86_64) using readline 5.2

6. Login

`sudo mysql -u root -p`

![img1](https://i.imgur.com/SgfCCq3.png)

7. Done
***
Sources:

[Wikipedia](https://en.wikipedia.org/wiki/MariaDB)

[ItzGeek](https://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/install-mariadb-on-ubuntu-16-04.html)

[Vultr](https://www.vultr.com/docs/how-to-install-apache-24-mariadb-10-and-php-7x-on-ubuntu-16-04)
