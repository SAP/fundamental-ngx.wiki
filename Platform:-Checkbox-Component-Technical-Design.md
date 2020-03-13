# Checkbox

## Summary

The checkbox is an input element which is used to represent a binary or ternary value field.


## Example

```
<fdp-checkbox
  [(ngModel)]="vote"
  [tristate]="false"></fdp-checkbox>
```

## Design

There is already a Fundamental NGX: Core implementation of [Checkbox](https://sap.github.io/fundamental-ngx/#/core/checkbox). As such the Platform Checkbox component will be a wrapper around the Core component, and will have the same property and/or event bindings.

As this is an `input control` it needs to implement the `FormFieldControl` as described in the [FormGroup Layout](https://github.com/SAP/fundamental-ngx/wiki/Platform:-FormGroup-Layout-Technical-Design) or extend existing [BaseInputComponent](https://github.com/ngx-meta/rules/blob/master/libs/fiori-rules/src/lib/ui/form/base.input.ts).

#Notes:
@Manju: Need description for the signature, like we have for other components.