# Angular Firebase Uploader

Angular Fire Uploader is built on top of AngularFire2 to add many of most wanted features, makes it incredibly easy to manage file uploads in your app.

### Features:

* Exposes all FireBase upload task functions (upload/pause/resume/cancel/delete).
* Events for every use case.
* Drag & drop directive.
* Click to select files function.
* Ability to set maximum file size.
* Generates unique file names.
* Generates thumbnails to preview image files.
* Resize image options before uploading.

**Mutliple files upload features:**

* Multiple files upload in queue.
* Sequentially and parallel uploads.
* Progress state for each file.
* Total progress state for all queued files.
* Ability to set maximum files count in the queue.
* Ability to set a delay between files upload.
* Prevents files duplication.

This project contains 3 packages:

* **@ngx-fire-uploader/core** Provides the upload service and drag&drop directive
* **@ngx-fire-uploader/photo** Provides a component to display and upload profile/cover pictures
* **@ngx-fire-uploader/manager** Provides a multiple files uploader component
