# Process Indicator/Wizard

## Summary

The Process Indicator or Wizard is a component which informs the use which "step" the user is currently on during a wizard-like process.

## Example

```html
<fdp-process [index]="3">
    <fdp-process-step>Step 1: Enter name</fdp-process-step>
    <fdp-process-step>Step 2: Enter age</fdp-process-step>
    <fdp-process-step>Step 3: Enter favorite food</fdp-process-step>
    <fdp-process-step>Step 4: Enter favorite animal</fdp-process-step>
</fdp-process>
```

## Property Bindings

### `index: Number`

The index of the current step.

***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/Internationalization-Supporting-in-@fundamental-ngx-platform)


Special Usecase: No
* `fdp-process-step` can be supported as:
```html
<fdp-process [index]="3">
    <fdp-process-step i18n="@@step1">Step 1: Enter name</fdp-process-step>
    <fdp-process-step i18n="@@step2">Step 2: Enter age</fdp-process-step>
    <fdp-process-step i18n="@@step3">Step 3: Enter favorite food</fdp-process-step>
    <fdp-process-step i18n="@@step4">Step 4: Enter favorite animal</fdp-process-step>
</fdp-process>
```

* The `index` attribute, if needed, can be supported by using [DecimalPipe](https://angular.io/api/common/DecimalPipe) which can automatically translate numbers depending on the locale. 

Redesign Required: No

***


## Notes

* Process Indicator should always show current step.
* The number of step shown should respond to page width. Maximum 5 steps, minimum 1 step.
* Steps which are not part of display set should be "stacked" to the left or right.
* The Process Indicator should be able to be RTL enabled.

Currently the "Wizard" is not part of the Fundamental-Styles component set. However it is on the "Requested Component" list in the Fundamental-Styles road map.