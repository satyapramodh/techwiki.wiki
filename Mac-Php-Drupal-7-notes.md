https://coolestguidesontheplanet.com/get-apache-mysql-php-and-phpmyadmin-working-on-osx-10-11-el-capitan/

After setup of XAMPP/MAMP/AMP (from the above blog post)

Step 1:
download drupal 7 zip, and copy its contents into /username/Sites

copy /drupal/sites/default/default.settings.php to /drupal/sites/default/settings.php with +666 permissions so drupal can write to it

create a /files folder at the same location with +777 permissions

visit the drupal site on the browser so it will start the setup. (setup needs a db name to be setup from phpmyadmin before hand)

after it finishes, u can check the site in the browser. Make sure to turn the settings.php file permissions back to +644 so only you can write to it.

