# This wiki is a tl;dr of this [youtube tutorial](https://www.youtube.com/playlist?list=PL15BE2E8313A4E809)

## Tutorial to setup AMP on Mac

[Get apache mysql php and phpmyadmin working on osx 10.11 el capitan](https://coolestguidesontheplanet.com/get-apache-mysql-php-and-phpmyadmin-working-on-osx-10-11-el-capitan/)


*After setup of XAMPP/MAMP/AMP (from the above blog post)*

###################################################

## Step 1:
- Download drupal 7 zip, and copy its contents into /username/Sites
- Copy `/drupal/sites/default/default.settings.php` to `/drupal/sites/default/settings.php` with `666` permissions so drupal can write to it
- Create a `/files` folder at the same location with `777` permissions
- Visit the drupal site on the browser so it will start the setup. (setup needs a db name to be setup from phpmyadmin before hand)
- After it finishes, u can check the site in the browser. Make sure to turn the `settings.php` file permissions back to `644` so only you can write to it.

###################################################
## Step 2:
- Make sure clean urls is enabled
- Clean urls means handling `html pushstate`

###################################################
## Theme:
- Download omega theme and set it as default
- Copy the subtheme from starterkits folder and update the .info file with the new theme details
also update css file names to theme name (needed for omega themes)

###################################################
## Navbar

Explore the navbar, create new content type
`project`
- Add tags field
- Add image field, set display size for image

###################################################

## Url aliasing
Allow auto url aliasing via a new module
- **Module:** [Pathauto](https://www.drupal.org/project/pathauto)

###################################################

## Blocks
- Customize blocks to show up on different pages using wildcards

###################################################

## Menus
- Menu hierarchy customization, adding new menus
- **Module:** [Menu block](https://www.drupal.org/project/menu_block)

###################################################

## Update module
- Make sure we set/unset maintenance mode
- Replace the module folder with the newer version
- `/update.php` - update db with changes in the module

###################################################

## Image styles
- Add new image styles with options to `resize`, `crop`, `desaturate`, `rotate`, `scale`
-- P.S Drupal uses GD toolkit (uses imagemagick internally?)

###################################################

###################################################
###################################################
###################################################
###################################################
###################################################
###################################################
###################################################
###################################################
###################################################

###################################################
###################################################
###################################################
###################################################
###################################################
###################################################
###################################################
###################################################
###################################################