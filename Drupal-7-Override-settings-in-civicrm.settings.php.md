# Info #
Override CiviCRM Settings
CiviCRM provides a web-based interface for configuring its settings. This approach is easy-to-use for new administrators who maintain a single site, but it presents challenges for sophisticated administrators who manage many copies of CiviCRM. CiviCRM 4.1 introduced a new settings system which allows administrators to override some settings by managing a custom PHP file.

###Steps
1. Open terminal
2. Go to 

`cd /home/ubuntu/html/domain/public_html/sites/default`

3. Open 

`civicrm.settings.php`

4. Create php custom dir

`mkdir /home/ubuntu/html/domain/public_html/sites/default/sites/default/files/civicrm/php_c`

5. Uncomment the following:
>
    $civicrm_setting['Directory Preferences']['uploadDir'] = '[civicrm.files]/upload' ;
    $civicrm_setting['Directory Preferences']['customFileUploadDir'] = '[civicrm.files]/custom';
    $civicrm_setting['Directory Preferences']['imageUploadDir'] = '[civicrm.files]/persist' ;
    $civicrm_setting['Directory Preferences']['customTemplateDir'] = '[civicrm.files]/templates_c';
    $civicrm_setting['Directory Preferences']['customPHPPathDir'] = '[civicrm.files]/php_c';
    $civicrm_setting['Directory Preferences']['extensionsDir'] = '[civicrm.files]/ext';
***
Sources

[CiviCRM](https://docs.civicrm.org/sysadmin/en/latest/customize/settings/)