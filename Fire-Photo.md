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

Now you can use `<fire-photo>`.

```html
<fire-photo [(value)]="photo" [disabled]="true"></fire-photo>
``` 

acts just like `<img [src]="photo">`.

When `[disabled]` is **false**, A placeholder overlay will show on top of the default image and user will be able to drop an image file on it or he can click to open the browser file dialog (similar to Twitter).

Once an image is selected, a preview image will replace the default image.


## Examples


### Two-ways data binding

```html
<fire-photo [(value)]="photoURL">
   Upload Cover Photo
</fire-photo>
```

```ts
export class FormExampleComponent {

  photoURL = DEFAULT_PIC_PATH;

}
```

### Two-way data binding with _ngModel_

```html
<fire-photo [(ngModel)]="photoURL">
   Upload Cover Photo
</fire-photo>
```

```ts
export class FormExampleComponent {

  photoURL = DEFAULT_PIC_PATH;

}
```


### Reactive forms

```html
<form [formGroup]="form">
   <fire-photo formControlName="photo">
      Upload Cover Photo
   </fire-photo>
</form>
```

```ts
import { FormControl, FormGroup } from '@angular/forms';

export class FormExampleComponent {

  photoURL = DEFAULT_PIC_PATH;

  form = new FormGroup({
    photo: new FormControl({ value: this.photoURL })
  });

}
```
