# Message flags
Flag or "unflag" a message:
``` php
/** @var \Webklex\PHPIMAP\Message $oMessage */
$oMessage->setFlag(['Seen', 'Spam']);
$oMessage->unsetFlag('Spam');
```