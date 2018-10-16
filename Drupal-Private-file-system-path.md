*How to set file path in drupal?*

#Steps

1. Open terminal
2. Go to the root webservers (**Note**: Not the webroot)

`cd /home/ubuntu/html/domain`

3. Mkdir private folder

`mkdir drupal_private`

4. Set user www-data

`chown www-data drupal_private`

5. Set permissions

`chmod 775 drupal_private`

6. Done


