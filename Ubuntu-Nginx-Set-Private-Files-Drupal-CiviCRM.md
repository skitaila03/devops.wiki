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

[Medium](https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940)
[Medium](https://medium.com/@jasonrigden/how-to-host-a-static-website-with-nginx-8b2dd0c5b301)



[CiviCRM Forum](https://forum.civicrm.org/index.php%3Ftopic=33760.0.html)