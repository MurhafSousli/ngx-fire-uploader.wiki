## FireUploaderRef Events

| Name                | Description                                                 |
| ------------------- | ----------------------------------------------------------- |
| **state$**          | Stream that emits when FireUploderRef state is changed.     |
| **files$**          | Stream that emits when new files are added to the queue.    |
| **value$**          | Stream that emits when download URLs of the uploaded files. |
| **progress$**       | Stream that emits when total upload progress.               |
| **active$**         | Stream that emits when uploading starts or stops.           |
| **success$**        | Stream that emits when a file is successfully uploaded.     |
| **complete$**       | Stream that emits when the upload operation has finished.   |
| **error$**          | Stream that emits when an error occurs.                     |
| **cancel$**         | Stream that emits when a uploading is canceled.             |
| **remove$**         | Stream that emits when a file is removed.                   |
| **reset$**          | Stream that emits when the uploader resets.                 |


## FireUploaderRef Functions

| Name                            | Description                                                              |
| ------------------------------- | ------------------------------------------------------------------------ |
| **start()**                     | Start upload task(s)                                                     |
| **pause()**                     | Pause any current upload task                                            |
| **resume()**                    | Resume any paused upload task                                            |
| **cancel(boolean?)**            | Cancel uploading - if parameter is true, it deletes any uploaded files   |
| **cancelItem(FileItem)**        | Cancel file upload for a specific file item                              |
| **removeItem(FileItem)**        | Remove the item from the queue, delete it from FireCloud if was uploaded |
| **addFiles(FileList)**          | Add files manually to the queue                                          |
| **select()**                    | Open the browser file dialog to select and files to the uploader queue   |
| **reset(boolean?)**             | Reset the uploader - if parameter is true, it deletes any uploaded files |

## FireUploader Service API

`FireUploader` is the gateway to access the uploader reference in your app. use it to create and destroy uploaders references.

```ts
constructor(private _fireUploader: FireUploader) {
  // The following line is sufficient to create or get an uploader ref as the default id is `root`.
  const uploaderRef: FireUploaderRef = _fireUploader.ref();

  // If you want to have more than one uploader at the same time, give it an id\
  // Uploader's config can also be set as a second optional parameter.
  const uploaderRef: FireUploaderRef = _fireUploader.ref('root', config);
}
```

| Name                           | Description                                           |
| ------------------------------ | ----------------------------------------------------- |
| Uploader.**hasRef(id)**        | Check if uploader reference exists.                   |
| Uploader.**ref(id?, config?)** | Get or create new uploader reference.                 |
| Uploader.**destroy(id)**       | Destroy uploader reference.                           |
| Uploader.**destroyAll()**      | Destroy all uploader references.                      |
| Uploader.**resetAll()**        | Reset all uploader references.                        |