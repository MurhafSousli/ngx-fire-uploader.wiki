## Inputs

| Name                    | Default            | Description                                             |
| ----------------------- | ------------------ | ------------------------------------------------------- |
| **[id]**                | null               | Uploader reference id.                                  |
| **[loadingTemplate]**   | loading css icon   | Embed custom loading template.                          |
| **[disabled]**          | false              | Disable the uploader acts as a normal img element.      |
| **[src]**               | null               | Default image source.                                   |
| **[paramName]**         | null               | Stores file with custom name in the firebase storage.   |
| **[paramDir]**          | null               | Stores file in directory, e.g. `photos/{FileName}`.     |
| **[uniqueName]**        | true               | Adds firebase timestamp to file's name.                 |
| **[autoStart]**         | false              | Starts uploading on file select.                        |
| **[thumbWidth]**        | 100                | Thumbnail width in px.                                  |
| **[thumbHeight]**       | 100                | Thumbnail height in px.                                 |
| **[thumbMethod]**       | `contain`          | The method used to generate the thumbnails.             |
| **[resizeMethod]**      | `crop`             | The method used to resize the images before uploading.  |
| **[resizeWidth]**       | null               | Image new width in px.                                  |
| **[resizeHeight]**      | null               | Image new height in px.                                 |
| **[resizeQuality]**     | null               | Quality of re-sized image between 0 and 1 (not on Edge).|


## Outputs

| Name              | Description                                             |
| ----------------- | ------------------------------------------------------- |
| **(progress)**    | Stream that emits when file state is changed            |
| **(file)**        | Stream that emits when file state is changed            |
| **(value)**       | Stream that emits when file state is changed            |
| **(complete)**    | Stream that emits when file state is changed            |
| **(active)**      | Stream that emits when file state is changed            |
| **(error)**       | Stream that emits when file state is changed            |

## Functions


| ----------------- | ------------------------------------------------------- |
| **select()**      | Stream that emits when file state is changed            |
| **start()**       | Stream that emits when file state is changed            |
| **pause()**       | Stream that emits when file state is changed            |
| **resume()**      | Stream that emits when file state is changed            |
| **reset()**       | Stream that emits when file state is changed            |