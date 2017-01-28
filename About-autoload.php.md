It is executed here:

https://github.com/modxcms/evolution/blob/v1.2/autoload.php.blank  
https://github.com/modxcms/evolution/blob/v1.2/index.php#L50

It can be used for any purpose, for example to add custom server-settings on run-time like

    <?php
    setlocale (LC_ALL, 'en_EN');
    ini_set('display_errors', '1');