## Overview

`FireUploader` is a plugin that extends `FireStorage` service to help you manage files upload easily.

- It provides `dropZone` directive to convert any element in your template to a file drop zone.
- It provide `select()` function that opens the browser file dialog without the need to create input file element in your template.
- It has built-in functions to help you organize the uploaded files in the cloud like specifying directory, prefixing file names, prevent duplication.
- It also has some utlities functions to resize image files.
- Many useful events.

## Installation

**NPM**

```bash
npm i -S firebase angularfire2 @ngx-fire-uploader/core
```

**YARN**

```bash
yarn add firebase angularfire2 @ngx-fire-uploader/core
```

## Import the module

Import `FireUploaderModule ` in the root module

```ts
import { AngularFireModule } from 'angularfire2';
import { AngularFireStorageModule } from 'angularfire2/storage';
import { FireUploaderModule } from '@ngx-fire-uploader/core';

@NgModule({
  imports: [
    // ...
    AngularFireModule.initializeApp(environment.firebase),
    AngularFireStorageModule,
    FireUploaderModule.forRoot()
  ]
})
export class AppModule {
}
```

## Usage


**Most basic example:**

```ts
import { FireUploader, FireUploaderRef } from '@ngx-fire-uploader/core';

@Component({ 
  template: `
    <div class="drop-zone-area" dropZone></div>
    <button (click)="uploaderRef.select()">select files</button>
  `
})
export class MyComponent implements OnInit, OnDestroy {

  // Fire uploader ref
  uploaderRef: FireUploaderRef;

  constructor(private _uploader: FireUploader) {
  }

  ngOnInit() {
    // Get uploader ref
    this.uploaderRef = this._uploader.ref();

    // Get the downloadUrls once file(s) are uploaded
    this.uploaderRef.value$.subscribe((downloadURLs: string[]) => {
      console.log(downloadURLs);
    });
  }

  ngOnDestroy() {
    this._uploader.destroy();
  }
}
```


`FireUploader` is a service, it can be used in components and services, the following basic example will explore the most useful events:

**Another example**

```ts
import { FireUploader, FireUploaderRef, FireUploaderConfig } from '@ngx-fire-uploader/core';


@Component({
  template: `
    <div class="drop-zone-area" dropZone>Drop files to here</div>
    <button (click)="select()">Select Files</button>
    <button (click)="start()">Start Upload</button>
    <button (click)="cancel()">Cancel Upload</button>
  `
})
export class MyComponent implements OnInit, OnDestroy {

  // Fire uploader ref
  uploaderRef: FireUploaderRef;

  // Fire uploader id
  uploaderId: string = 'ref-id';

  // Fire uploader config
  uploaderConfig: FireUploaderConfig = {
    multiple: true,
    autoStart: false
  };

  constructor(private _uploader: FireUploader) {
  }

  ngOnInit() {
    // Get uploader ref and set the config
    this.uploaderRef = this._uploader.ref(this.uploaderId, this.uploaderConfig);

    this.uploaderRef.files$.subscribe((file: FileItem) => {
      // Emits the file items once user add them to the uploader queue (before the upload starts)
      // Suitable for displaying files preview or thumbnails
    });

    this.uploaderRef.value$.subscribe((downloadURLs: string[]) => {
      // Emits the download urls once files are uploaded
      // Here you get the download urls for the files the have been uploaded successfully.
      // Suitable to set the download urls in angular forms
    });

    this.uploaderRef.complete$.subscribe((files: FileItem[]) => {
      // Emits when the upload has been completed
      // Suitable to display the log after files uploading is completed
      // You can check which files have been successfully uploaded and which have not
    });

    this.uploaderRef.progress$.subscribe((progress: FireUploaderProgress) =>
      // Emits the total upload progress
    );

    this.uploaderRef.error$.subscribe((err: any) => {
      // Catch errors
    });
  }

  // Open the browser file dialog
  select() {
    this.uploaderRef.select();
  }

  // Start uploading
  upload() {
    // If "autoStart" is true in the config, then you don't need this
    this.uploaderRef.start();
  }

  ngOnDestroy() {
    this._uploader.destroy(this.uploaderId);
  }
}
```

#### For more details, check the following API's:

- [FireUploader Service API](https://github.com/MurhafSousli/ngx-fire-uploader/wiki/FireUploader-Service-API)
- [FireUploaderRef API](https://github.com/MurhafSousli/ngx-fire-uploader/wiki/FireUploaderRef-API)
- [FireUploader Config API](https://github.com/MurhafSousli/ngx-fire-uploader/wiki/FireUploader-Config-API)