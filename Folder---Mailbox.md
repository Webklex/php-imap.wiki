# Folder / Mailbox
List all available folders:
``` php
/** @var \Webklex\PHPIMAP\Client $oClient */

/** @var \Webklex\PHPIMAP\Support\FolderCollection $aFolder */
$aFolder = $oClient->getFolders();
```

Get a specific folder:
``` php
/** @var \Webklex\PHPIMAP\Client $oClient */

/** @var \Webklex\PHPIMAP\Folder $oFolder */
$oFolder = $oClient->getFolder('INBOX.name');
```