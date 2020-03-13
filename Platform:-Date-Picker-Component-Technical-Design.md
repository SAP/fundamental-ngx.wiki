# Date Picker

## Summary

The DatePicker is an input component for selecting a date or date range.

See Fundamental NGX:Core implementation of [Date Picker](https://sap.github.io/fundamental-ngx/#/core/datePicker).

## Example

```html
<fdp-date-picker
  [(ngModel)]="startDate"
  [type]="'single'"
  [format]="MM/dd/yyyy"
  [compact]="true"
  [state]="'valid'"
  [disabled]="true"
  >
</fdp-date-picker>
```

## Design

The Platform DatePicker component will be a wrapper around the Core DatePicker component, and should use the Core component, `fd-date-picker` in its template. As such, the bindings for the Platform DatePicker component are the are the same as the bindings for the [Core DatePicker component](https://github.com/SAP/fundamental-ngx/blob/master/libs/core/src/lib/date-picker/date-picker.component.ts) and should be passed down to the Core component.

As this is an input control it needs to implement the `FormFieldControl` as described in the [FormGroup Layout](https://github.com/SAP/fundamental-ngx/wiki/Platform:-FormGroup-Layout-Technical-Design) or extend existing [BaseInputComponent](https://github.com/ngx-meta/rules/blob/master/libs/fiori-rules/src/lib/ui/form/base.input.ts).


### Notes
Manju: 
1) Detailed documentation required, like we have it for other components