
```ts

import { Component } from '@angular/core';
import { Observable } from 'rxjs/Observable';
import { map } from 'rxjs/operators';

@IonicPage()
@Component({
  selector: 'page-post-create',
  templateUrl: 'post-create.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class PostCreatePage {

    // Get uploader ref and set the config
    this.uploaderRef = this._uploader.ref(this.id, {
      multiple: true,
      accept: 'image/*',
      autoStart: true,
      thumbWidth: this.thumbWidth,
      thumbHeight: this.thumbHeight,
      resizeWidth: this.resizeWidth,
    });

    // Get generated thumbnail
    this.uploaderRef.files$.pipe(
      filter((files: FileItem[]) => !!files.length),
      map((files: FileItem[]) => files[0]),
      switchMap((file: FileItem) => {
        this.file.emit(file);
        return file.snapshot$.pipe(
          filter((state: FileSnapshot) => !!state.thumbnail),
          take(1),
          tap((snapshot: FileSnapshot) => {
            // Do something with the file (Useful for showing files details before uploading) 
          })
        );
      })
    ).subscribe();

    this.uploaderRef.value$.subscribe((downloadURLs: string[]) => {
      const donwloadURLsArray = downloadURLs;
      // Do something with uploaded files urls
    });

    this.uploaderRef.active$.subscribe((active: boolean) => {
      this.setLoading(active);
      this.active.next(active);
    });

    this.uploaderRef.complete$.subscribe((files: FileItem[]) => {
      // Useful to reset the uploader on complete
      this.uploaderRef.reset(); 
    });

    if (this.file.observers.length) {
      this.uploaderRef.files$.subscribe((files: FileItem[]) =>
        this.file.next(files[0])
      );
    }

    if (this.progress.observers.length) {
      this.uploaderRef.progress$.subscribe((progress: UploaderProgress) =>
        this.progress.next(progress)
      );
    }

    if (this.error.observers.length) {
      this.uploaderRef.error$.subscribe((err: any) => this.error.next(err));
    }
  }

  ngOnChanges() {
    // Set default image
    this.updateState({photo: this.src});

    if (this.uploaderRef instanceof FireUploaderRef) {
      // Update uploader's config when inputs change
      this.uploaderRef.setConfig({
        autoStart: this.autoStart,
        thumbWidth: this.thumbWidth,
        thumbHeight: this.thumbHeight,
        thumbMethod: this.thumbMethod,
        resizeHeight: this.resizeHeight,
        resizeMethod: this.resizeMethod,
        resizeWidth: this.resizeWidth,
        resizeMimeType: this.resizeMimeType,
        resizeQuality: this.resizeQuality
      });
    }
  }

  // Open file dialog
  select() {
    if (!this.disabled) {
      this.uploaderRef.select();
    }
  }

  // Start Uploading
  start() {
    this.uploaderRef.start();
  }

  // Pause Uploading
  pause() {
    this.uploaderRef.pause();
  }

  // Resume Uploading
  resume() {
    this.uploaderRef.resume();
  }

  // Reset
  reset() {
    this.uploaderRef.reset();
    this.setImage(this.src);
  }

  setLoading(loading: boolean) {
    this.updateState({loading});
  }

  setImage(path: string) {
    this.state$.next({photo: path});
  }

  private updateState(state: FirePhotoState) {
    this.state$.next({...this.state$.value, ...state});
  }
}
```