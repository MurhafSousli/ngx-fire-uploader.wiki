## Overview

`<fire-manager>` is a component meant for uploading a mutliple files to firebase cloud.

## Usage

Import the `FireManagerModule`

```ts
import { AngularFireModule } from 'angularfire2';
import { AngularFireStorageModule } from 'angularfire2/storage';
import { FireManagerModule } from '@ngx-fire-uploader/manager';

@NgModule({
  imports: [
    // ...
    AngularFireModule.initializeApp(environment.firebase),
    AngularFireStorageModule,
    FireManagerModule.forRoot()
  ]
})
export class AppModule {
}
```

**Example:**

```html
<fire-manager (value)="onValue($event)"></fire-manager>
```
```ts
@Component({ ... })
export class BasicExampleComponent {

  onValue(downloadURLs: string[]) {
    console.log(downloadURLs);
  }

}
```
