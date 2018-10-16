*How to install drupal?*
# Info #
**Drupal** is a free and open source content-management framework written in PHP and distributed under the GNU General Public License. Drupal provides a back-end framework for at least 2.3% of all web sites worldwide – ranging from personal blogs to corporate, political, and government sites. Systems also use Drupal for knowledge management and for business collaboration.
### Steps
1. Download drupal using [drush](https://github.com/skitaila03/devops/wiki/Ubuntu-Drush-Download-Drupal-7)
2. Go to the website 
3. Select an instalation profile

![img1](https://i.imgur.com/k1Sh0Eo.png)

4. Choose language

![img2](https://i.imgur.com/2a5fr32.png)


5. Requirments problems

* Give permissions 777 for installation 

`sudo chmod -R 777 /home/ubuntu/domain/public_html/drupal`

* Copy default.settings

`sudo cp /home/ubuntu/domain/public_html/drupal/sites/default/default.settings.php /home/ubuntu/domain/public_html/drupal/sites/default/settings.php`

![img3](https://i.imgur.com/BoJZJKh.png)

6. Setup Database 

![img4](https://i.imgur.com/FVK1qB4.png)


7. Configure website

* Insert e-mail, user creditals

![img5](https://i.imgur.com/S1SqhPp.png)

7. Finish Installation

* Fix permissions after you finished installing all the modules.

`cd /home/ubuntu/domain/public_html/`

`sudo chown -R ubuntu:www-data *`

`sudo find . -type d -exec chmod 755 {} \;`

`sudo find . -type f -exec chmod 640 {} \;`

* Fix files permissions

`cd /home/ubuntu/html/domain/public_html/drupal/sites/default`

`sudo find files -type f -exec chmod 664 {} \;`

`sudo chown www-data -R files`

![img6](https://i.imgur.com/oh537hv.png)

***
Sources:

[Wikipedia](https://en.wikipedia.org/wiki/Drupal)