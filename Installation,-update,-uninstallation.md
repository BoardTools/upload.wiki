Here you can find the instructions about how to install/update/uninstall Upload Extensions from the GitHub repository.

*For installations of the extension uploaded from the CDB on phpbb.com please see [the official FAQ](https://www.phpbb.com/customise/db/extension/upload/faq).*

*****************************************************************

####The latest **stable** version of the extension on github.com: https://github.com/BoardTools/upload/archive/master.zip

*****************************************************************

For testing new features and bug fixes you can use the latest development version.  
The latest **development** version of the extension on github.com: https://github.com/BoardTools/upload/archive/develop.zip

# Installation
You can install this extension on the latest version of [phpBB 3.1](https://www.phpbb.com/downloads/) or on the latest development version of [phpBB 3.1-dev](https://github.com/phpbb/phpbb3) by doing the following:

1. Download the extension from the sources described above.
2. Check out the existence of the folder `/ext/boardtools/upload/` in the root of your board folder. Create folders if necessary.
3. Copy the contents of the downloaded `upload-master` (or `upload-develop`) folder to `/ext/boardtools/upload/`. If you've done it correctly, you'll have the extension's `composer.json` file at `(your board's root)/ext/boardtools/upload/composer.json`.
4. Navigate in the ACP to `Customise -> Extension Management -> Manage extensions -> Upload Extensions`.
5. Click `Enable`.

# Update
## Quick update
1. Navigate in the ACP to `Customise -> Extension Management -> Upload extensions`.
2. When an update is available, you will see an update button on the page.
3. Click on it and also click on other `Update` buttons that will appear on the screen. And the extension will be updated!

## Standard update
1. Download the updated extension from the sources described above.
2. Navigate in the ACP to `Customise -> Extension Management -> Manage extensions -> Upload Extensions` and click `Disable`.
3. Copy the contents of the downloaded `upload-master` (or `upload-develop`) folder to `/ext/boardtools/upload/`. If you've done it correctly, you'll have the extension's `composer.json` file at `(your board's root)/ext/boardtools/upload/composer.json`.
4. Navigate in the ACP to `Customise -> Extension Management -> Manage extensions -> Upload Extensions` and click `Enable`.
5. Click `Details` or `Re-Check all versions` link to follow updates.

# Uninstallation
Navigate in the ACP to `Customise -> Extension Management -> Manage extensions -> Upload Extensions` and click `Disable`.

For permanent uninstallation click `Delete Data` and then you can safely delete the `/ext/boardtools/upload/` folder.