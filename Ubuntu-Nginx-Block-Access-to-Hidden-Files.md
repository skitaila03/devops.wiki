*How to block access to hidden files in nginx?*
# Info #
Block access to "hidden" files and directories whose names begin with a period. This includes directories used by version control systems such as Subversion or Git to store control files.

### Steps
1. Open terminal
2. Edit Nginx Domain Server Block

`sudo nano /etc/nginx/sites-available/domain`

3. Add the following
>
    server {
       #...
       #Other configuration

       location ~ (^|/)\. {
              return 403;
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
