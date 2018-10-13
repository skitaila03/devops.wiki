# Info #
**Nginx** is a web server which can also be used as a reverse proxy, load balancer, mail proxy and HTTP cache. The software was created by Igor Sysoev and first publicly released in 2004. A company of the same name was founded in 2011 to provide support and Nginx plus paid software.

### Steps
1. Open terminal
2. Update local package index 

`sudo apt-get update`

3. Install nginx via apt-get

`sudo apt-get install nginx`

4. Adjust the firewall

`sudo ufw allow 'Nginx FULL'`

5. Verify the changes

`sudo ufw status`

![img1](https://i.imgur.com/rMv2dDP.png)

If the firewall return status inactive type 

`sudo ufw enable`

6. Start nginx server

`sudo systemctl start nginx`

7. Enble nginx server on boot

`sudo systemctl enable nginx`

8. Check nginx status

`sudo systemctl status nginx`

![img2](https://i.imgur.com/Ucau9H9.png)

9. Visit the website

![img3](https://i.imgur.com/C9834vA.png)

***
Sources:

[Wikipedia](https://en.wikipedia.org/wiki/Nginx)
[ItzGeek](https://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/install-mariadb-on-ubuntu-16-04.html)
[Vultr](https://www.vultr.com/docs/how-to-install-apache-24-mariadb-10-and-php-7x-on-ubuntu-16-04)