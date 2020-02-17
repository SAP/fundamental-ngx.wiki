# Summary

CheckboxGroup provides multi-select option built on top of `Checkbox` component. Since we dont want to layout checkbox 1 by 1 we need to create this component aggregating its functionalities. 

Just like every input control it needs to implement the `FormFieldControl` as described in the [FormGroup Layout](https://github.com/SAP/fundamental-ngx/wiki/Platform:-FormGroup-Layout-Technical-Design) or extend existing [BaseInputComponent](https://github.com/ngx-meta/rules/blob/master/libs/fiori-rules/src/lib/ui/form/base.input.ts) to leverage some of the functionality. This documents focuses only on new and specific bindings to this component

### 1. Render selection based on list 

```html
<fdp-checkbox-group [list]="colors" [value]="initialValue" [placeholder]>
</fdp-checkbox-group>
```