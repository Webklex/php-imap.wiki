# Attachments
Save message attachments:
``` php
/** @var \Webklex\PHPIMAP\Message $oMessage */

/** @var \Webklex\PHPIMAP\Support\AttachmentCollection $aAttachment */
$aAttachment = $oMessage->getAttachments();

$aAttachment->each(function ($oAttachment) {
    /** @var \Webklex\PHPIMAP\Attachment $oAttachment */
    $oAttachment->save("/some/path/");
});
```