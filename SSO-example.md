Code example:

```php
<?php

// Enable RainLoop Api and include index file 
$_ENV['RAINLOOP_INCLUDE_AS_API'] = false;
include '/var/www/rainloop/index.php';

//
// Get sso hash
//
// @param string $email
// @param string $password
// @param string $login = ''
// @return string 
//
$ssoHash = \RainLoop\Api::GetUserSsoHash('user@yourdomain.com', 'super-puper-password');

// redirect to webmail sso url
\header('Location: http://yourdomain.com/rainloop/?sso&hash='.$ssoHash);

```