# Fetch a specific message
Get a specific message by uid (Please note that the uid is not unique and can change):
``` php
/** @var \Webklex\PHPIMAP\Folder $oFolder */

/** @var \Webklex\PHPIMAP\Message $oMessage */
$oMessage = $oFolder->query()->getMessage($msgn = 1);
```