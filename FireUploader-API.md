## FireUploaderRef Events

| Name           | Description                                               |
| -------------- | --------------------------------------------------------- |
| state$         | Stream that emits when FireUploderRef state is changed.   |
| files          | Stream that emits when new files are added to the queue.  |
| progress       | Stream that emits when total upload progress.             |
| active         | Stream that emits when uploading starts or stops.         |
| success        | Stream that emits when a file is successfully uploaded.   |
| complete       | Stream that emits when the upload operation has finished. |
| reset          | Stream that emits when the uploader resets.               |
| error          | Stream that emits when an error occurs.                   |
| cancel         | Stream that emits when a uploading is cancelled.          |
| remove         | Stream that emits when a file is removed.                 |


## FireUploaderRef Functions

| Name                      | Description                                           |
| ------------------------- | ----------------------------------------------------- |
| Uploader.**start()**      | Start file upload.                                    |
| Uploader.**addFiles()**   | Add files to the queue.                               |
| Uploader.**removeFile()** | Remove file from the queue.                           |
| Uploader.**pause()**      | Pause all files that are being uploaded.              |
| Uploader.**resume()**     | Resume all files that are being paused.               |
| Uploader.**cancel()**     | Cancel file upload.                                   |
| Uploader.**clear()**      | Clear the queue, reset the uploader.                  |

## FireUploader Service API

`FireUploader` is the gateway to access the uploader reference in your app. use it to create and destroy uploaders references.

```ts
constructor(private _fireUploader: FireUploader) {
  // The following line is sufficent to create/get an uploader ref as the default id is `root`.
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