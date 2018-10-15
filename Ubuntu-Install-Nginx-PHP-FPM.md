# Info #
**FPM** (FastCGI Process Manager) is an alternative PHP FastCGI implementation with some additional features (mostly) useful for heavy-loaded sites.

### Steps
1. Open terminal
2. Update local package index 

`sudo apt-get update`

3. Install php-fpm via apt-get

`sudo apt-get install php7.2-fpm`

4. Configure the PHP Processor

`sudo nano /etc/php/7.2/fpm/php.ini`

Uncomment **cgi.fix_pathinfo** and set it to **0**

`cgi.fix_pathinfo=0`

Save

5. Start php-fpm server

`sudo systemctl start php7.2-fpm`

6. Enble php-fpm server on boot

`sudo systemctl start php7.2-fpm`

7. Create html domain directory

`mkdir -p /home/ubuntu/html/domain/public_html` 

8. Set permissions 755 default for html domain directory

`setfacl -d -m -R u::rwx /home/ubuntu/html/domain/public_html`

`setfacl -d -m -R g::rx /home/ubuntu/html/domain/public_html`

`setfacl -d -m -R o::rx /home/ubuntu/html/domain/public_html`

9. Create html logs directory

`mkdir -p /home/ubuntu/html/domain/logs`

10. Create logs files

`touch /home/ubuntu/html/domain/logs/access.log`

`touch /home/ubuntu/html/domain/logs/error.log`

11. Change permissions on log files

`sudo chown :www-data /home/ubuntu/html/domain/logs/access.log`

`sudo chmod 775 /home/ubuntu/html/domain/logs/access.log`

`sudo chown :www-data /home/ubuntu/html/domain/logs/error.log`

`sudo chmod 775 /home/ubuntu/html/domain/logs/error.log`

12. Configure Nginx to Use the PHP Processor

* Enter in nginx config path

`cd /etc/nginx/sites-available`

* Create a new server block confing file

`sudo touch domain`

* Edit config file

`sudo nano domain`

> 

        server {

	        listen 80;

	        listen [::]:80;

	        root /home/ubuntu/html/domain/public_html;

	        access_log /home/ubuntu/html/domain/logs/access.log;
	        error_log /home/ubuntu/html/domain/logs/error.log;

	        index index.php index.html index.htm index.nginx-debian.html;

	        server_name domain www.domain;

	        location / {
		        try_files $uri $uri/ =404;
	        }

	        location ~ \.php$ {
		        fastcgi_split_path_info ^(.+?\.php)(|/.*)$;
		        include snippets/fastcgi-php.conf;
		        include fastcgi_params;
		        fastcgi_param HTTP_PROXY "";
        	        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        	        fastcgi_param PATH_INFO $fastcgi_path_info;
        	        fastcgi_param QUERY_STRING $query_string;
        	        fastcgi_intercept_errors on;

		        fastcgi_pass unix:/run/php/php7.2-fpm.sock;
	        }
        }


13. Link sites-available to sites-enabled

`sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com`

14. Restart php-fpm

`sudo systemctl restart php7.2-fpm`

![img1](https://i.imgur.com/MhV9IpD.png)
***
Sources:

[PHP](http://php.net/manual/ro/install.fpm.php)

[DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-in-ubuntu-16-04)

[AlbertoGrespan](https://albertogrespan.com/blog/running-multiple-domains-or-subdomains-in-nginx-with-server-blocks/)