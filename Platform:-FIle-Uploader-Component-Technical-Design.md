# File Uploader

## Summary
The File Uploader is an input element for uploading files to the application.

## Example

```html
<fdp-file-uploader
    [(ngModel)]="newFiles"
    [multiple]="true"
    [accept]="'.png,.jpg,.gif'"
    [maxFileSize]="1048572">
</fdp-file-uploader>
```

## Design
The Fundamental NGX: Core has an implementation of a file upload component called [FileInput](https://sap.github.io/fundamental-ngx/#/core/file-input). We could utilize the FileInput component in the Platform FileUploader component. As such the bindings for the components will be the same.

As this is an input control it needs to implement the `FormFieldControl` as described in the [FormGroup Layout](https://github.com/SAP/fundamental-ngx/wiki/Platform:-FormGroup-Layout-Technical-Design) or extend existing [BaseInputComponent](https://github.com/ngx-meta/rules/blob/master/libs/fiori-rules/src/lib/ui/form/base.input.ts).
