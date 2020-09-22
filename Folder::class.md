
| Method            | Arguments                                                                           | Return            | Description                                    |
| ----------------- | ----------------------------------------------------------------------------------- | :---------------: | ---------------------------------------------- |
| hasChildren       |                                                                                     | bool              | Determine if folder has children.              |
| setChildren       | array $children                                                                     | self              | Set children.                                  |
| delete            |                                                                                     |                   | Delete the current Mailbox                     |
| subscribe         |                                                                                     |                   | Subscribe to the current Mailbox               |
| unsubscribe       |                                                                                     |                   | Unsubscribe from the current Mailbox           |
| idle              | callable $callback(Message $new_message)                                            |                   | Idle the current folder                        |
| move              | string $mailbox                                                                     |                   | Move or Rename the current Mailbox             |
| rename            | string $mailbox                                                                     |                   | Move or Rename the current Mailbox             |
| getStatus         |                                                                                     | array             | Returns status information on the current mailbox |
| examine           |                                                                                     | array             | Returns status information on the current mailbox |
| appendMessage     | string $message, string $options, string $internal_date                             | bool              | Append a string message to the current mailbox |
| getClient         |                                                                                     | Client            | Get the current Client instance                |
| query             | string $charset = 'UTF-8'                                                           | WhereQuery        | Get the current Client instance                |
| messages          | string $charset = 'UTF-8'                                                           | WhereQuery        | Alias for Folder::query()                      |
| search            | string $charset = 'UTF-8'                                                           | WhereQuery        | Alias for Folder::query()                      |
   