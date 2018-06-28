
## What needs documentation?
All Components (especially the shared-components) should start with a small header with a basic overview of the purpose and functionality of said component. An example of how to include this component should be added with the "@example"-tag.

Functions outside of the Angular-Lifecycle should also receive a small header including a short summary and information on the parameters and return values (type and short description).   

## Examples (WIP)

### Components
```
/**
 * The UploadFormComponent provides a Drag&Drop-Zone but also opens a File-Picker as an onClick-event.
 *
 * @example
 * <app-upload-form [uploadMethod]="'POST'"
                    [uploadPath]="uploadPath"
                    [additionalData]="null"
                    (onFileSelectedChange)="null"
                    (onFileUploaded)="onFileUploaded($event)"
                    (onAllUploaded)="onAllUploaded()">
    </app-upload-form>
 */
@Component({
    selector: 'app-upload-form',
    templateUrl: './upload-form.component.html',
    styleUrls: ['./upload-form.component.scss']
})
export class UploadFormComponent implements OnInit, OnChanges {
```
### Functions
```
/**
* Checks if the mimeType of the transmitted file is acceptable
* @param event - Upload event that also contains the file
*/
checkMimeTypeOfFile(event) {
```

## Compodoc (WIP)
As of now Angular does not support a documentation of components with TypeDoc directly. For this reason we decided to use Compodoc (https://compodoc.app) to generate and serve the documentation.