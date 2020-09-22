| Method         | Arguments                      | Return         | Description                                            |
| -------------- | ------------------------------ | :------------: | ------------------------------------------------------ |
| getContent     |                                | string or null | Get attachment content                                 |     
| getMimeType    |                                | string or null | Get attachment mime type                               |     
| getExtension   |                                | string or null | Get a guessed attachment extension                     |     
| getId          |                                | string or null | Get attachment id                                      |        
| getName        |                                | string or null | Get attachment name                                    |        
| getContent     |                                | string or null | Get attachment content                                 |                
| setSize        |                                | int or null    | Get attachment size                                    |        
| getType        |                                | string or null | Get attachment type                                    |        
| getDisposition |                                | string or null | Get attachment disposition                             | 
| getContentType |                                | string or null | Get attachment content type                            | 
| save           | string $path, string $filename | boolean        | Save the attachment content to your filesystem         |    
| mask           | string $mask = null            | Mask           | Get a masked instance                                  |
| setMask        | string $mask                   | Attachment     | Set the mask class                                     |
| getMask        |                                | string         | Get the current mask class name                        |