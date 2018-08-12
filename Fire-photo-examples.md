## Two-ways data binding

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

## Two-way data binding with _ngModel_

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


## Reactive forms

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
