## File Item

Each file added to the uploader queue has its own state and upload task.

You can get the file item using the `UploaderRef.files$` stream which emits once the user adds a file.

You might only use this to read the state of the file item.

 > **FileItem** functions are meant to be used internally, do not use them directly, use the `FireUploaderRef` functions instead.

### FileItem API

| Name           | Description                                             |
| -------------- | ------------------------------------------------------- |
| state          | File state which is a type of `FileState`               |
| state$         | Stream that emits when file state is changed            |

### FileState API

| Name           | Description                                              |
| -------------- | -------------------------------------------------------- |
| name           | File name                                                |
| type           | File type                                                |
| extension      | File extension                                           |
| thumbnail      | File thumbnail (if the file is an image)                 |
| downloadURL    | File download URL after it is uploaded                   |
| active         | Whether the file is being uploaded                       |
| state          | Upload task state from `AngularFireStorage`              |
| progress       | Uploading progress                                       |


