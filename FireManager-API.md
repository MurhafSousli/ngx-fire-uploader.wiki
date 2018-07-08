## Inputs

| Name                    | Default                | Description                                             |
| ----------------------- | ---------------------- | ------------------------------------------------------- |
| **[id]**                | null                   | Uploader reference id.                                  |
| **[paramName]**         | null                   | Stores file with custom name in the firebase storage.   |
| **[paramDir]**          | null                   | Stores file in directory, e.g. `photos/{FileName}`.     |
| **[uniqueName]**        | true                   | Adds firebase timestamp to file's name.                 |
| **[multiple]**          | true                   | Enables multiple file select.                           |
| **[accept]**            | null                   | The accepted files types.                               |
| **[parallelUploads]**   | 1                      | Maximum number of files uploading at a time.            |
| **[maxFiles]**          | 20                     | Maximum files count in the queue.                       |
| **[maxFileSize]**       | null                   | Maximum file size in MB.                                |
| **[autoStart]**         | false                  | Starts uploading on file select.                        |
| **[thumbWidth]**        | 100                    | Thumbnail width in px.                                  |
| **[thumbHeight]**       | 100                    | Thumbnail height in px.                                 |
| **[thumbMethod]**       | `contain`              | The method used to generate the thumbnails.             |
| **[resizeMethod]**      | `crop`                 | The method used to resize the images before uploading.  |
| **[resizeWidth]**       | null                   | Image new width in px.                                  |
| **[resizeHeight]**      | null                   | Image new height in px.                                 |
| **[resizeQuality]**     | null                   | Quality of re-sized image between 0 and 1 (not on Edge).|

## Outputs

| Name              | Description                                                            |
| ----------------- | ---------------------------------------------------------------------- |
| **(progress)**    | Stream that emits uploading progress.                                  |
| **(files)**       | Stream that emits when an image file is selected.                      |
| **(value)**       | Stream that emits the download URL once available.                     |
| **(complete)**    | Stream that emits once the upload operation has finished.              |
| **(active)**      | Stream that emits uploading active state.                              |
| **(error)**       | Stream that emits when an error occurs.                                |
| **(success)**     | Stream that emits the file item when once it is uploaded successfully. |
| **(cancel)**      | Stream that emits when a uploading is canceled.                        |
| **(remove)**      | Stream that emits when a file is removed.                              |
| **(reset)**       | Stream that emits when the uploader resets.                            |

## Functions

| Name              | Description                                             |
| ----------------- | ------------------------------------------------------- |
| **select()**      | Open the browser file dialog to select the file.        |
| **start()**       | Start the upload task.                                  |
| **pause()**       | Pause the active upload task.                           |
| **resume()**      | Resume the upload task.                                 |
| **reset()**       | Reset the uploader.                                     |