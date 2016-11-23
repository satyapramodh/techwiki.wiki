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

## Install WYSIWYG
- Install the editor to use Microsoft word like editor.
- **Module:** [WYSIWYG](https://www.drupal.org/project/wysiwyg)
- After enabling the module, visit its configuration and download the popular `CKEditor`
- **`Note`** If you get the error that version cannot be detected, do this

- Go to `/modules/wysiwyg/editors/ckeditor.inc`, at `line:83`

- 
`if (preg_match('@version:\'(?:CKEditor )?([\d\.]+)(?:.+revision:\'([\d]+))?@', $line, $version)) {`

- with 

- `if (preg_match('@version:\"(?:CKEditor )?([\d\.]+)(?:.+revision:\"([\d]+))?@', $line, $version)) {`

- This is because the pattern that wysiwyg searches to determine ckeditor version hasn't been modified for the newest ckeditor version.

[Source](https://www.drupal.org/node/1069012#comment-8483733)

###################################################

## Contact form

- **Module:** [Webform](https://www.drupal.org/project/webform)
- Can create really customizable contact forms, with different settings for each recipient, customizable form fields, etc

###################################################

## Views

- **Module:** [Views](https://www.drupal.org/project/views), [Ctools - Chaos Tools](https://www.drupal.org/project/ctools)
- `block view`, `page view`
- content filters within a block
- handle contextual filters in block views by assigning values to different fields (this will enable selective content via internal WHERE clauses)

## IMCE - Image upload

- **Module:** [IMCE](https://www.drupal.org/project/imce), [IMCE Bridge](https://www.drupal.org/project/imce_wysiwyg)
- Upload images via imce within the Wysiwyg editor

## Updating Drupal Core

- `Backup` the old drupal folder
- Download the new drupal version
- Replace all folders `except Sites`
- Run update at `/update.php`

###################################################

## reCaptcha

- **Module** - [reCaptcha](https://www.drupal.org/project/recaptcha)
- In recaptcha settings, provide form id that you want recaptcha to show up in!
- `Form id error`: If you face form id error, make sure the `-` is changed to `_`.

###################################################

## Tip:

- **Module:** [Module Filter](https://www.drupal.org/project/module_filter)
- New UI for modules with search and filters

###################################################

## Slideshow

- **Module:** [Views Slideshow](https://www.drupal.org/project/views_slideshow), [Flex Slider](https://www.drupal.org/project/flexslider), [FlexSlider Views](https://www.drupal.org/project/flexslider_views_slideshow)
- To use Flex slider as a `Views Slider`, we need the `flexslider_views_slideshow` module as well.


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