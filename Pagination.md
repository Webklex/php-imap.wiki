# Pagination
Paginate a query:
``` php
/** @var \Webklex\PHPIMAP\Folder $oFolder */

/** @var \Illuminate\Pagination\LengthAwarePaginator $paginator */
$paginator = $oFolder->query()->since('15.03.2018')->paginate();
```
Paginate a message collection:
``` php
/** @var \Webklex\PHPIMAP\Support\MessageCollection $aMessage */

/** @var \Illuminate\Pagination\LengthAwarePaginator $paginator */
$paginator = $aMessage->paginate();
```
View example for a paginated list:
``` php
/** @var \Webklex\PHPIMAP\Folder $oFolder */

/** @var \Illuminate\Pagination\LengthAwarePaginator $paginator */
$paginator = $oFolder->search()
->since(\Carbon::now()->subDays(14))->get()
->paginate($perPage = 5, $page = null, $pageName = 'imap_blade_example');
```

``` html
<table>
    <thead>
    <tr>
        <th>UID</th>
        <th>Subject</th>
        <th>From</th>
        <th>Attachments</th>
    </tr>
    </thead>
    <tbody>
        <?php if($paginator->count() > 0): ?>
            <?php foreach($paginator as $oMessage): ?>
            <tr>
                <td><?php echo $oMessage->getUid(); ?></td>
                <td><?php echo $oMessage->getSubject(); ?></td>
                <td><?php echo $oMessage->getFrom()[0]->mail; ?></td>
                <td><?php echo $oMessage->getAttachments()->count() > 0 ? 'yes' : 'no'; ?></td>
            </tr>
            <?php endforeach; ?>
        <?php else: ?>
            <tr>
                <td colspan="4">No messages found</td>
            </tr>
        <?php endif; ?>
    </tbody>
</table>

<?php echo $paginator->links(); ?>
```
> You can also paginate a Folder-, Attachment- or FlagCollection instance.
