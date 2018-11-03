Those of us who use MacOS X are spoiled most of the time by the ready availability of point-and-click installers.  We often choose our open source applications solely on the availability of such an installer.  Unfortunately there is no MacOS X installer for Rainloop, so until recently there was little reason for MacOS users to pick Rainloop versus other web mail applications.

If you are reading this it's likely you found this page while searching for alternatives to the popular Roundcube web mail application, which has a MacOS X installer created by Topidesk.  Roundcube became nonfunctional under MacOS X High Sierra because Roundcube requires PHP 5, a feature that was removed in Server 5.4 with no easy option to enable it again.  While Roundcube still installs just fine it gives only the dreaded (and not especially informative) "No data saved" error if you try to use it.

Luckily Rainloop is a PHP 7 application which works well under High Sierra / Server 5.4.  Unluckily there's still no MacOS X installer, but it is not difficult to install if you are familiar with open source software or you are able to perform a few simple commands with the Terminal application and create and edit a few text files.

For those of you who come from an open source background you will at first be pleased to learn that MacOS X Server is comprised almost entirely of commonly used open source applications such as Apache, Dovecot and Postfix.  If you dive it and try to make changes as you might when using Linux, however, you'll rapidly learn that:

* Configuration files aren't in their familiar UNIXey locations.
* Apple uses unique XML-format ".plist" files for at least some parts of configuration.
* Some configuration files are generated or edited by the Server application.
* Some configuration files are broken into smaller components for easier management by the Server application.

Don't be daunted by the lack of an installer or be intimidated by having to do some things The Apple Way.  Rainloop is not difficult to install with a little bit of guidance.

## Step 1: Create the web application directory and install Rainloop
Apple prefers to install web applications in /Library/Server/Web/Data/WebApps.  Even though Apple has done a very good job of not destroying customized configurations and data, I am still leery of putting much in the way of non-Apple code or data under /Library/Server.  Accordingly these instructions document how to put it in /usr/local/www instead.

First, launch Terminal and use its shell to create an installation directory for the Rainloop WebApp:

    $ sudo mkdir -p /usr/local/www/rainloop/WebApp

Next, unpack Rainloop into that directory.  (This example unpacks the Community package available from www.rainloop.net, but to my knowledge the only difference between that and a GitHub package is whether you get a zip or a tar file.)

    $ cd /usr/local/www/rainloop/WebApp
    $ sudo curl http://www.rainloop.net/repository/webmail/rainloop-community-latest.zip --output rainloop-community-latest.zip
    $ sudo unzip rainloop-community-latest.zip
    $ sudo rm rainloop-community-latest.zip

Set the file permissions for the web application:

    $ sudo find . -type d -exec chmod 755 {} \;
    $ sudo find . -type f -exec chmod 644 {} \;

Change the ownership and group of the web application:

    $ sudo chown -R root:_www .

The group must be "_www" to give Apache permission to modify files in Rainloop's "data" directory.  The owner need not be "root" although that is typical for MacOS web applications.

Lastly, Rainloop needs to be able to write to the "data" directory:

    $ sudo chmod 775 data

This completes the WebApp installation process.  Now, we need to configure Apple's version of Apache to use it.

## Step 2: Create http.rainloop.conf
The WebApp needs an Apache configuration file stub.  Create /usr/local/www/rainloop/httpd.rainloop.conf thus:

    Alias "/rainloop" "/usr/local/www/rainloop/WebApp"
    
    <Directory "/usr/local/www/rainloop/WebApp">
     AllowOverride All
     Options -Indexes +FollowSymLinks
    
      <IfModule mod_php7.c>
        # PHP errors are suppressed by default on MacOS X Server, which makes debugging
        # installation or runtime problems much more difficult.  This enables them and
        # writes them to the Apache error log.
        php_flag   log_errors  On
        php_value  error_log   /var/log/apache2/error_log
    
        # Users regularly want to upload large-ish media.  This boost the upload/post
        # limits to more modern values.
        php_value  upload_max_filesize   50M
        php_value  post_max_size         51M

        # Give a somewhat more generous memory limit so that it is very unlikely to
        # fail needlessly.  If you are running a large installation you may want to use
        # a less generous value.
        php_value  memory_limit         256M
      </IfModule>
    </Directory>

    # The Rainloop data directory MUST NOT be accessible from the outside.                                                                               
    <Directory "/usr/local/rainloop/WebApp/data">
      Order allow,deny
      Deny from all
    </Directory>

## Step 3: Create com.github.rainloop.plist
The final integration step is to create the plist file that MacOS X Server will use to configure its version of Apache and provide the information that Server needs to turn the web application on and off.  This file specifies:

* The name of the WebApp that will be displayed by the Server application.
* The path to the httpd.rainloop.conf Apache configuration file stub we created above.
* The need for PHP 7.
* The SSL policy the application wants/requires.

Create /Library/Server/Web/Config/apache2/webapps/com.github.rainloop.plist with these contents:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    
    <plist version="1.0">
    <dict> 
      <key>includeFiles</key>
      <array>
        <string>/usr/local/www/rainloop/httpd.rainloop.conf</string>
      </array>
      <key>name</key>
      <string>com.github.rainloop</string>
      <key>displayName</key>
      <string>Rainloop Web Mail</string>       
      <key>requiredModuleNames</key>
      <array>
        <string>php7_module</string>
      </array>
      <key>installationIndicatorFilePath</key>
      <string>/usr/local/www/rainloop/httpd.rainloop.conf</string>
      <key>sslPolicy</key>    <!-- Determines webapp SSL behavior -->
      <integer>0</integer>    <!-- 0: default, UseSSLWhenEnabled -->
                              <!-- 1: UseSSLAlways -->
                              <!-- 2: UseSSLOnlyWhenCertificateIsTrustable -->
                              <!-- 3: UseSSLNever -->
                              <!-- 4: UseSSLAndNonSSL -->
    </dict>
    </plist>

Note that while the sslPolicy 0 (UseSSLWhenEnabled) shown here provides the best chance of creating a functioning installation, it can result in an insecure configuration if your website isn't using HTTPS.  A value of 1 (UseSSLAlways) ensures that you cannot accidentally expose your web mail without encryption, and a value of 2 (UseSSLOnlyWhenCertificateIsTrustable) mandates that the HTTPS connection must have a trusted certificate and therefore be much more difficult to spoof.  The other two values are rarely a good idea.  You should consider your particular circumstances and change this value as appropriate.

## Step 4: Final MacOS X Server configuration steps
With the magic .plist sauce in place the WebApp should now be recognized by the Server application, but there are several settings in the Server application that need to be set for it to function.

Launch the Server application and select Websites on the left panel.  Double-click on the SSL version of the website that is to use the WebApp, then click the "Advanced Settings" button.  You should see "Rainloop Web Mail" in the "Make these web apps available on this website" box.  Check its box and select "OK".

## Step 5: Configure Rainloop with the admin panel
At this point the normal Rainloop configuration can be performed using the admin panel:

    https://example.com/rainloop/?admin

There is plenty of documentation elsewhere that walks through the Rainloop admin panel so I won't cover most of that here, but if you intend to use Rainloop to access MacOS X Server's Mail services then there are a few things that must be configured "just so".

If you intend to access MacOS X Server's Mail services then go into "Domains" and create an entry for your email domain.  Supply your host's name for both IMAP and SMTP services, and change "Secure" to "SSL/TLS" for each.  This will automatically change the IMAP port to 993 and the SMTP port to 465, which are the correct values.  "Use short login" should be unchecked for both.

Use the "Test" button to verify that communication to the mail services is working.

## Step 6: Making login work with MacOS X Server
At this point everything will be working ... but if you try to log in to the Rainloop application it will fail because Rainloop's out-of-the-box configuration defaults to "plain" (unencrypted/unhashed) password values which are no longer allowed by MacOS X Server.

Unfortunately the Rainloop admin panel does not expose the settings for forcing encrypted/hashed passwords.  You must manually edit the Rainloop application.ini file, found in /usr/local/www/rainloop/WebApp/data/_data_/_default_/configs/application.ini to correct this.

The four values that must be changed are all found in two pairs in the [labs] section of the file.  They should be changed to:

    imap_use_auth_plain = Off
    imap_use_auth_cram_md5 = On
    
    smtp_use_auth_plain = Off
    smtp_use_auth_cram_md5 = On

These settings will be live as soon as you save the application.ini file, after which you should (finally!) be able to login to Rainloop at:

    https://example.com/rainloop

## Scripts
I have created two scripts for installation and deinstallation,
enjoy
Thorsten.

**install.sh**

	#!/bin/bash
		
	usrid=`id -u`
	
	if [[ ${usrid} -ne 0 ]]
	then
			echo "This script will install Rainloop web mailer on Mac OS X Server"
			echo "It must be called as root i.e. invoked with sudo"
			echo "Usage: sudo $0"
			exit 0
	fi
	
	if [[ ! -d /usr/local/www/rainloop/WebApp ]]
	then
			mkdir -p /usr/local/www/rainloop/WebApp
			cd /usr/local/www/rainloop/WebApp
			curl http://www.rainloop.net/repository/webmail/rainloop-community-latest.zip --output rainloop-community-latest.zip
			unzip rainloop-community-latest.zip
			rm rainloop-community-latest.zip
			find . -type d -exec chmod 755 {} \;
			find . -type f -exec chmod 644 {} \;
			chown -R root:_www .
			chmod 775 data
	fi
	
	if [[ ! -f /usr/local/www/rainloop/httpd.rainloop.conf ]]
	then
			cat > /usr/local/www/rainloop/httpd.rainloop.conf <<EOF1
	Alias "/rainloop" "/usr/local/www/rainloop/WebApp"
	
	<Directory "/usr/local/www/rainloop/WebApp">
	 AllowOverride All
	 Options -Indexes +FollowSymLinks
	
	  <IfModule mod_php7.c>
		# PHP errors are suppressed by default on MacOS X Server, which makes debugging
		# installation or runtime problems much more difficult.  This enables them and
		# writes them to the Apache error log.
		php_flag   log_errors  On
		php_value  error_log   /var/log/apache2/error_log
	
		# Users regularly want to upload large-ish media.  This boost the upload/post
		# limits to more modern values.
		php_value  upload_max_filesize   50M
		php_value  post_max_size         51M
	
		# Give a somewhat more generous memory limit so that it is very unlikely to
		# fail needlessly.  If you are running a large installation you may want to use
		# a less generous value.
		php_value  memory_limit         256M
	  </IfModule>
	</Directory>
	
	# The Rainloop data directory MUST NOT be accessible from the outside.                                                                               
	<Directory "/usr/local/rainloop/WebApp/data">
	  Order allow,deny
	  Deny from all
	</Directory>
	EOF1
	fi
	
	if [[ ! -f /Library/Server/Web/Config/apache2/webapps/com.github.rainloop.plist ]]
	then
			cat > /Library/Server/Web/Config/apache2/webapps/com.github.rainloop.plist <<EOF2
	<?xml version="1.0" encoding="UTF-8"?>
	<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
	
	<plist version="1.0">
	<dict> 
	  <key>includeFiles</key>
	  <array>
		<string>/usr/local/www/rainloop/httpd.rainloop.conf</string>
	  </array>
	  <key>name</key>
	  <string>com.github.rainloop</string>
	  <key>displayName</key>
	  <string>Rainloop Web Mail</string>       
	  <key>requiredModuleNames</key>
	  <array>
		<string>php7_module</string>
	  </array>
	  <key>installationIndicatorFilePath</key>
	  <string>/usr/local/www/rainloop/httpd.rainloop.conf</string>
	  <key>sslPolicy</key>    <!-- Determines webapp SSL behavior -->
	  <integer>0</integer>    <!-- 0: default, UseSSLWhenEnabled -->
							  <!-- 1: UseSSLAlways -->
							  <!-- 2: UseSSLOnlyWhenCertificateIsTrustable -->
							  <!-- 3: UseSSLNever -->
							  <!-- 4: UseSSLAndNonSSL -->
	</dict>
	</plist>
	EOF2
	fi
	
	# stop web service
	serveradmin stop web
	# adjust config file
	sed -i .bak -e "s/imap_use_auth_plain' => array(true)/imap_use_auth_plain' => array(false)/;s/imap_use_auth_cram_md5' => array(false)/imap_use_auth_cram_md5' => array(true)/;s/smtp_use_auth_plain' => array(true)/smtp_use_auth_plain' => array(false)/;s/smtp_use_auth_cram_md5' => array(false)/smtp_use_auth_cram_md5' => array(true)/" /usr/local/www/rainloop/WebApp/rainloop/v/1.12.1/app/libraries/RainLoop/Config/Application.php
	# start up newly web app and update apache config files
	webappctl start com.github.rainloop
	# start web service
	serveradmin start web
	APACHECTL=$(command -v server-apachectl || command -v apachectl)
	"$APACHECTL" graceful
	
	# open admin page for initial set up
	open https://localhost/rainloop/?admin

**uninstall.sh**

	#!/bin/bash
	
	usrid=`id -u`
	
	if [[ ${usrid} -ne 0 ]]
	then
			echo "This script will uninstall Rainloop web mailer from Mac OS X Server"
			echo "It must be called as root i.e. invoked with sudo"
			echo "Usage: sudo $0"
			exit 0
	fi
	
	serveradmin stop web
	webappctl stop com.github.rainloop
	
	rm /usr/local/www/rainloop/httpd.rainloop.conf
	rm /Library/Server/Web/Config/apache2/webapps/com.github.rainloop.plist
	rm -rf /usr/local/www/rainloop/WebApp
	
	serveradmin start web
	
	APACHECTL=$(command -v server-apachectl || command -v apachectl)
	
	"$APACHECTL" graceful