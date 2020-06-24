# Date Picker

## Summary

The DatePicker is an input component for selecting a date or date range.

See Fundamental NGX:Core implementation of [Date Picker](https://sap.github.io/fundamental-ngx/#/core/datePicker).

## Platform vs. Core Implementation
* The Platform Date Picker component will implement the `FormFieldControl` interface, thus can be used with in the `FormField` component.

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

***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/WIP:-Internationalization-Supporting-in-@fundamental-ngx-platform)

_Core's Datepicker is handling i18n in its own way: [core internationalization](https://sap.github.io/fundamental-ngx/#/core/datePicker#combobox-internationalization)_

Special Usecase: No

Redesign Required: No

***

### Notes
Manju: 
1) Detailed documentation required, like we have it for other components