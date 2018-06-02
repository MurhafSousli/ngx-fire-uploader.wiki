![screencapture-localhost-4200-2018-05-31-20_06_53](https://user-images.githubusercontent.com/8130692/40796660-7a9872cc-650e-11e8-8049-eb6b0dcd52c0.png)

### Installation

NPM

```
npm i -S @ngx-fire-uploader/core @ngx-fire-uploader/photo
```

YARN

```
yarn add @ngx-fire-uploader/core @ngx-fire-uploader/photo
```

### Usage

Import `FireUploaderModule` and `FirePhotoModule` in your module

```ts
import { FireUploaderModule } from '@ngx-fire-uploader/core';
import { FirePhotoModule } from '@ngx-fire-uploader/photo';

@NgModule({
  imports: [
    // ..
    FireUploaderModule.forRoot(),
    FirePhotoModule.forRoot()
  ]
})
export class AppModule { }
```

You can also pass config through the `forRoot()` function, see [Config API]()

***

The most basic usage is to get the uploaded picture URL from `(value)` output

```html
<fire-photo #uploader [src]="defaultPic" (value)="onDownloadURL($event)">
  Change profile picture
</fire-photo>

<button (click)="uploader.start()">Upload photo</button>
```

### Full list of inputs and outputs

```ts
 <fire-photo [id]="instanceId"
             [src]="settings.coverPic"
             [loadingTemplate]="loadingTemplate"
             [disabled]="false"
             [dropZone]="true"
             [uniqueName]="false"
             [paramName]="'user-photo'"
             [paramDir]="'profile-pictures'"
             [autoStart]="true"
             [thumbWidth]="100"
             [thumbHeight]="100"
             [thumbMethod]="'contain'"
             [resizeMethod]="'crop'"
             [resizeWidth]="600"
             [resizeHeight]="600"
             [resizeQuality]="1"
             (active)="onActive($event)"
             (progress)="onProgress($event)"
             (files)="onFiles($event)"
             (reset)="onReset()"
             (value)="onDownloadURL($event)"
             (success)="onSuccess($event)"
             (error)="onError($event)"
             (complete)="onDownloadURL($event)">
   Change cover photo
</fire-photo>
```

Reactive Form Example

```ts
import { ViewChild } from '@angular/core';
import { FirePhotoComponent } from '@ngx-fire-uploader/photo';

@Component({
   template: `
    <form *ngIf="form" [formGroup]="form">
      <div class="cover-photo">
         <fire-photo [src]="defaultPic" (value)="onDownloadURL($event)">
           Change profile picture
         </fire-photo>
      </div>
   </form>
   `
})
export class EditProfileComponent {

  form: FormGroup;

  constructor(formBuilder: FormBuilder) { 

    this.form = formBuilder.group({
      profilePic: [DefaultImageSrc],
    });
  }
  onDownloadURL(downloadURL: string) {
    this.form.controls['profilePic'].setValue(downloadURL);
  }
}
```

Basic Example

```ts
import { ViewChild } from '@angular/core';
import { FirePhotoComponent } from '@ngx-fire-uploader/photo';

@Component({
   template: `
      <fire-photo #uploader [src]="defaultPic" (value)="onDownloadURL($event)">
        Change profile picture
      </fire-photo>
   `
})
export class EditProfileComponent {
  
  @ViewChild(FirePhotoComponent) uploader: FirePhotoComponent;

  selectFiles() {
    this.uploader.select();
  }

  startUpload() {
    this.uploader.start();
  }

  setUploaderConfig(config: FirePhotoConfig) {
    this.uploader.setConfig(config);
  }
  // OTHER FUNCTIONS
  //  this.uploader.pause();
  //  this.uploader.resume();
  //  this.uploader.cancel();
  //  this.uploader.remove();
  //  this.uploader.reset();
}
```