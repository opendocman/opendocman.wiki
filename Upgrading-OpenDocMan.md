# Upgrading OpenDocMan
## Things You Need to Do to Upgrade OpenDocMan
* [Download](http://www.opendocman.com/download/) the latest release of OpenDocMan.
* Unzip the downloaded file to a folder inside your web server.
* Print this page out so you have it handy during the installation.
* ALWAYS backup your database, documents repository, and opendocman software BEFORE YOU UPGRADE. You have been warned!!!

## 2 Minute Upgrade

1. Download and unzip the lastest OpenDocMan package, if you haven't already.
1. Rename your current “old” version of opendocman (ex. mv opendocman opendocman_old). You will need a few values from the old config.php file (but not the config file itself since opendocman creates a new config).
1. Place the “new” OpenDocMan software folder in the desired location on your web server and give it the name of your “old” folder (ex. 'mv opendocman-1.2.6.x opendocman).
1. Make sure the new files have the proper ownership and permissions that match your old folder.
1. Run the OpenDocMan installation script by accessing the opendocman folder URL in a web browser.
1. Fill out the necessary form fields during the installer. Refer to your old opendocman config.php file for some of the values needed for the upgrade.
1. When you get to the last page, you click on the upgrade link that matches your version (or the closest version that is greater than your current).
1. This will then execute any database updates and you should then be able to visit your site and login usual.

### Notes
There may be a situation where you get to the last page of the installer and you don't see your version listed as an upgradeable path (ex. you have 1.2.5.4, but you only see upgrades for 1.2.5.3, and 1.2.5.7). In these cases, it means that between 1.2.5.3 and 1.2.5.6 there were no other database changes. In this case, the closest upgrade to click on would be 1.2.5.7.

In simple terms, if you seen an upgrade for 1.2.5.3, and you are running 1.2.5.4, then you already have the database updates needed for 1.2.5.3 so you would then choose the upgrade above your version.

