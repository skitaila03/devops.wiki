*How to setup files private for civicrm-drupal?*

# Steps #
1. Open terminal
2. Edit Nginx Domain Server Block

`sudo nano /etc/nginx/sites-available/domain`

3. Add the following
>
    server {
       #...
       #Other configuration

       location ~* /(sites/default/)?files/civicrm/(upload|ConfigAndLog|custom)/ {
            	internal;
    	}

       #...
       #Other configuration#
    }

4. Save
5. Restart nginx

`sudo systemctl restart nginx`

***
Sources:

[CiviCRM Forum](https://forum.civicrm.org/index.php%3Ftopic=33760.0.html)