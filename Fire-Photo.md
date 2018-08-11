## Overview

`<fire-photo>` is a component meant for displaying and uploading a single image file, suitable for a profile picture or a cover picture.

## Usage

Import the `FirePhotoModule`

```ts
import { AngularFireModule } from 'angularfire2';
import { AngularFireStorageModule } from 'angularfire2/storage';
import { FireUploaderModule } from '@ngx-fire-uploader/core';
import { FirePhotoModule } from '@ngx-fire-uploader/photo';

@NgModule({
  imports: [
    // ...
    AngularFireModule.initializeApp(environment.firebase),
    AngularFireStorageModule,
    FireUploaderModule.forRoot()
    FirePhotoModule.forRoot()
  ]
})
export class AppModule {
}
```

Now you can add `<fire-photo>` in your component template.

`<fire-photo [src]="defaultImg" [disabled]="true"></fire-photo>` acts just like `<img [src]="defaultImg">`.

When `[disabled]` is **false**, A placeholder overlay will show on top of the default image and user will be able to drop an image file on it or he can click to open the browser file dialog (similar to Twitter).

Once an image is selected, a preview image will replace the default image.

**Example:**

```html
<fire-photo #photoUploader
            [src]="defaultProfilePhoto"
            [disabled]="disabled"
            (value)="onPhotoDownloadUrl($event)">
  Upload Profile Photo
</fire-photo>

<button *ngIf="disabled" class="btn btn-orange" (click)="disabled = false">
   Change Photo
</button>

<button *ngIf="!disabled" class="btn" (click)="cancel(photoUploader)">
   Cancel
</button>

<button *ngIf="!disabled" class="btn btn-orange" (click)="saveChanges(photoUploader)">
   Save Changes
</button>
```
```ts
import { FirePhotoComponent } from '@ngx-fire-uploader/photo';

@Component({ ... })
export class ProfilePicExampleComponent {

  disabled = true;
  defaultImage = 'PATH_TO_DEFAULT_IMAGE';

  saveChanges(uploader: FirePhotoComponent) {
    uploader.start();
    this.disabled = true;
  }

  cancel(uploader: FirePhotoComponent) {
    uploader.reset();
    this.disabled = true;
  }

  onPhotoDownloadUrl(downloadURL: string) {
    console.log(downloadURL);
  }
}
```
