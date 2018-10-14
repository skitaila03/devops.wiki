# Info #
**PHP** (Hypertext Preprocessor) is an open-source server-side scripting language designed primarily for creating dynamic interactive websites. PHP is one of the most popular languages and it is freely available for redistribution and modifications. PHP can be run on almost any web server ( e.g. Nginx, Apache) and every OS platform (Linux, Mac OS, Windows). 

### Steps
1. Open terminal
2. Update local package index 

`sudo apt-get update`

3. Install software-properties-common via apt-get

`sudo apt-get install software-properties-common python-software-properties`

4. Add the ondrej PPA and update your sources

`sudo add-apt-repository -y ppa:ondrej/php`

`sudo apt-get update`

5. Install php via apt-get

`sudo apt-get install php7.2 php7.2-cli php7.2-common`

6. Install php extenssions via apt-get

`sudo apt-get install php7.2-curl php7.2-gd php7.2-json php7.2-mbstring php7.2-intl php7.2-mysql php7.2-xml php7.2-zip`

7. Check pvp version

`php -v`

![img1](https://i.imgur.com/WQv8OzF.png)

***
Sources:
[RoseHosting](https://www.rosehosting.com/blog/how-to-install-php-7-2-on-ubuntu-16-04/)