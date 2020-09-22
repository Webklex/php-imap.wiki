# Installation
1) Install decoding modules:
``` shell
sudo apt-get install php*-mbstring php*-mcrypt && sudo apache2ctl graceful
```

1.1) (optional) Install php-imap module if you are having encoding problems:
``` shell
sudo apt-get install php*-imap && sudo apache2ctl graceful
```

You might also want to check `phpinfo()` if the extensions are enabled.

2) Now install the PHP-IMAP package by running the following command:
``` shell
composer require webklex/php-imap
```

3) Create your own custom config file like [config/imap.php](src/config/imap.php):
