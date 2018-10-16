How to fix permissions on web root folder in drupal 7

* Fix permissions after you finished installing all the modules.

# Steps #

1. Go to the webroot

`cd /home/ubuntu/domain/public_html/`

2. Change group to www-data

`sudo chown -R ubuntu:www-data *`

3. Give permissions 755 to the folders

`sudo find . -type d -exec chmod 755 {} \;`

4. Give permissions 640 to the files

`sudo find . -type f -exec chmod 640 {} \;`


5. Go to the sites/default


`cd /home/ubuntu/html/domain/public_html/drupal/sites/default`

6. Give files permissions 664

`sudo find files -type f -exec chmod 664 {} \;`

7. Change user to www-data

`sudo chown www-data -R files`

8. Locate .htaccess

`cd /home/ubuntu/html/domain/public_html/drupal/`

`locate .htaccess`

9. Set permission 444 on .htaccess

`sudo chmod 444 /home/ubuntu/html/devops-compucorp.ml/public_html/drupal/.htaccess`

`sudo chmod 444 /home/ubuntu/html/domain/public_html/drupal/sites/default/files/.htaccess`

10. Done


***
Sources

[Drupal](https://www.drupal.org/node/244924](Drupal)
