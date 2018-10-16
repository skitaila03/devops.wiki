* How to enable job in civicrm*
# Steps #
1. Open terminal
2. Type

>
      sudo drush \
         -r /home/ubuntu/html/domain/public_html/drupal \
         -l https://domain/drupal \
          -u root \
          civicrm-api job.execute

3. Done
***
Sources:

[CiviCRM](https://docs.civicrm.org/sysadmin/en/latest/setup/jobs/)
