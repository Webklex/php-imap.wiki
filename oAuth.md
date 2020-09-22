# oAuth
If you are using google mail or something similar, you might want to use oauth instead:
``` php
/** @var \Webklex\PHPIMAP\Client $oClient */
$oClient = new Client([
    'host' => 'imap.gmail.com',
    'port' => 993,
    'encryption' => 'ssl',
    'validate_cert' => true,
    'username' => 'example@gmail.com',
    'password' => 'PASSWORD',
    'authentication' => "oauth",
    'protocol' => 'imap'
]);

//Connect to the IMAP Server
$oClient->connect();
```