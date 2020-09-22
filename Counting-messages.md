# Counting messages
Count all available messages matching the current search criteria:
``` php
/** @var \Webklex\PHPIMAP\Folder $oFolder */

//Count all messages
/** @var \Webklex\PHPIMAP\Support\MessageCollection $aMessage */
$count = $oFolder->query()->all()->count();

//Count all messages since march 15 2018
$count = $oFolder->query()->since('15.03.2018')->count();
```