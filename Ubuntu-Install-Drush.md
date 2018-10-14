*How to install drush on ubuntu*
# Info #
**Drush ** (DRUpal SHell[1][2]) is a computer software shell-based application used to control, manipulate, and administer Drupal websites. On the surface, drush is a tool for updating site modules, however Drush has a more comprehensive list of features.

### Steps
1. Open terminal
2. Install composer globally

`curl -sS https://getcomposer.org/installer | php`

`sudo mv composer.phar /usr/local/bin/composer`

3. Install zip & unzip

`sudo apt-get install zip`

`sudo apt-get install unzip`

4. Install drush globally (for your user), you can specify the version

`composer global require drush/drush:7.*`


5. Add the composer path to your path (in your *.bashrc* or *.zshrc* or other)

`export PATH="$HOME/.config/composer/vendor/bin:$PATH"`

6. Install drush via apt-get

`sudo apt-get install drush`

7. Upgrade drush

`sudo drush dl drush --destination='/usr/share'`

8. Give writeable permission to the .drush

`cd /home/$USER`

`sudo chown -R $USER .drush

9. Install php 7.2 xml

`sudo apt-get install php7.2-xml`

10. Install php pear

`sudo apt-get install php-pear`

10. Install Console_Table

`sudo pear install Console_Table`

9. Check drush

`drush --version`
***
Sources:

[Wikipedia](https://en.wikipedia.org/wiki/Drush)

[Drupal](https://www.drupal.org/node/1248790)

[GitHub](https://github.com/drush-ops/drush/issues/3226)