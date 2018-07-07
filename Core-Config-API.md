## Set the default config

Using FireUploaderModule

```ts
FireUploaderModule.forRoot(config)
```

Or using FireUploader service 

```ts
FireUploader.setConfig(config)
```

**id** is optional param used to specify which FireUploaderRef config to set, default: 'root'

## Set config for a specific uploader instance

You can set the config when you create a new instance of `FireUploaderRef`

```ts
FireUploader.ref('ref-id', config)
```

Or

```ts
const uploaderRef: FireUploaderRef = FireUploader.ref('ref-id');
uploaderRef.setConfig(config);
```

## FireUploaderConfig API


| Name                  | Default            | Description                                             |
| --------------------- | ------------------ | ------------------------------------------------------- |
| paramName             | null               | Stores file with custom name in the firebase storage.   |
| paramDir              | null               | Stores file in directory, e.g. `photos/{FileName}`.     |
| uniqueName            | true               | Adds current date to file's name.                       |
| multiple              | true               | Enables multiple file select.                           |
| accept                | null               | The accepted files types.                               |
| parallelUploads       | 1                  | Maximum number of files uploading at a time.            |
| maxFiles              | 20                 | Maximum files count in the queue.                       |
| maxFileSize           | null               | Maximum file size in MB.                                |
| autoStart             | false              | Starts uploading on file select.                        |
| thumbs                | true               | Generate thumbnails for image files.                    |
| thumbWidth            | 100                | Thumbnail width in px.                                  |
| thumbHeight           | 100                | Thumbnail height in px.                                 |
| thumbnailMethod       | `contain`          | The method used to generate the thumbnails.             |
| resizeMethod          | `crop`             | The method used to resize the images before uploading.  |
| resizeWidth           | null               | Image new width in px.                                  |
| resizeHeight          | null               | Image new height in px.                                 |
| resizeQuality         | 1                  | Quality of re-sized image between 0 and 1 (not on Edge). |
| resizeMimeType        | original mime type | The mime type of the resized image e.g. `image/jpeg`.   |


 > NOTE: Images will be resized before uploading if `resizeWidth` or `resizeHeight` is set


