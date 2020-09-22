# Idle
Every time a new message is received, the server will notify the client and return the new message.
``` php
/** @var \Webklex\PHPIMAP\Folder $oFolder */
$oFolder->idle(function($message){
    echo $message->subject."\n";
});
```