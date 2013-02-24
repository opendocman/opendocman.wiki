# Customization of a Theme
The best way to start off with OpenDocMan themes is to customize one of the included themes. To customize the "default" theme:
* Copy the "default" folder contents into a new folder "mynewtheme"
* You can edit the header.tpl file which links to the default/css/default.css file and change it to point to the new location (ex. mynewthtme/css/default.css).
* Login as the OpenDocMan site root user, select "Admin->Site Settings" then select your new theme file as the "theme" setting.
* On the next page-load you should now be using your new theme. 

## Creating a New Theme
* If you are interested in creating a new theme from scratch:
* Create a new theme folder (ex. templates/mynewtheme)
* Create the header.tpl file - This should contain all of your HTML starting with <code><!DOCTYPE html>
* </code> but should not include the <code></body></code> tag (which will be included in your footer.tpl file)
* Create the footer.tpl file - This should contain the footer area of your site that displays below the OpenDocMan content and should include <code></body></code> and <code></html></code> tags.
* When creating your own header.tpl file make sure to copy the line that is commented in the templates/default/header.tpl file. This will make sure that the common template files are loaded.

## Accessing Variables Inside Your Template
There are some OpenDocMan generated Smarty variables available to you inside your new template. Here is a brief list of them:
* $g_title - The global site title
* $title - The page title passed in from OpenDocMan
* $g_base_url - The global base URL for your site (as set in your site settings)
* $g_lang_* - These are language variables used for internationalization. If the language file contains the phrase name of "test_phrase", then to access that interpreted string inside your template you would append "$g_lang_" to the front of that, making it "$g_lang_test_phrase".
* $isadmin - Are then an administrator user?
* $isroot - Are they the root user?
* $username - Their assigned username
* $breadcrumb - The system-generated breadcrumb navigation
* $lastmessage - The last error/success message


## Over-riding common template files
If you would like to re-design any of the templates which are found inside the common/ template folder you can do so by simply including a file with the same name inside your template folder.

For example, lets say you wanted to make a change to the common login template. You would create a new file inside your template named login.tpl (ex. templates/mynewtheme/login.tpl). When OpenDocMan is opening a theme file for a specific page, it will search first inside the current theme folder, then inside the "common" theme folder.

