*How to enable robots.txt in nginx server block?*
# Steps #

1. Open terminal
2. Edit Nginx Domain Server Block

`sudo nano /etc/nginx/sites-available/domain`

3. Add the following
>
    server {
       #...
       #Other configuration

       location = /robots.txt {
        	allow all;
        	log_not_found off;
        	access_log off;
       }

       #...
       #Other configuration#
    }

4. Save
5. Restart nginx

`sudo systemctl restart nginx`

***
Sources:

[Drupal](https://www.nginx.com/resources/wiki/start/topics/recipes/drupal/)
