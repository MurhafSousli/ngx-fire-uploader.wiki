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

The most basic usage is to get the uploaded picture URL from `(value)` output

```html
<fire-photo #uploader [src]="defaultPic" (value)="onDownloadURL($event)">
  Change profile picture
</fire-photo>

<button (click)="uploader.start()">Upload photo</button>
```