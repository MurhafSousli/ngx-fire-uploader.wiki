## Setting FireUploader config globally

Using FireUploaderModule

```ts
FireUploaderModule.forRoot(config?: FireUploaderConfig)
```

Or using FireUploader service 

```ts
FireUploader.setConfig(config: FireUploaderConfig, id?: string)
```

**id** is optional param used to specify which FireUploaderRef config to set, default: 'root'

## Setting FireUploaderRef config for specific instance

Set the config with FireUploaderRef constructor

```ts
FireUploader.ref(id: string, config?: FireUploaderConfig): FireUploaderRef
```

Or

```ts
FireUploader.ref(id: string, config?: FireUploaderConfig): FireUploaderRef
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


