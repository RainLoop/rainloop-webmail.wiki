This page stands to help you if you're experiencing an issue during the installation.

## (1) Installer can't be use for update. Please, delete previous version.

### Description
You're trying to run installer.php but you have already done it before. 

### How to fix
Remove the directory (**it will cause a loss of data, so be sure you've done a backup before!**) where installer.php stands, and download it again.

## (2) Your PHP version is lower than the minimal required 5.3.0!

### Description 
The PHP version you're using is too old to run RainLoop.

### How to fix
1.    update it;
2.    check that the right version is linked for your PHP command with `php --version`. If this is not the case, please refer to your OS documentation.

## (3) The following PHP extensions are not available in your PHP configuration!

### Description
Some dependencies are missing on your system.

### How to fix
Please refer to [this](http://pear.php.net/manual/en/guide.users.commandline.installing.php) manual.

## (4/5) Cannot save file/folder

### Description
RainLoop cannot write in this directory.

### How to fix
Check that RainLoop has enough rights to write in this directory (+w mode on UNIX).

## (6/7) Cannot connect to repository

### Description
The installer is unable to download the package.

### How to fix
1.    check your Internet connection;
2.    check that PclZip is installed on your system (if error code is 7).

## (8) Cannot unzip package

### Description
RainLoop failed in unzipping the package.

### How to fix
1.    check you have enough rights to write in the directory;
2.    remove this directory and try again.
