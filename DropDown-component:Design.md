 ## Signature:
### Dropdown component with various attributes:

```html
<fdp-select  
        [btnType]='default|noborder|regular'
        [glyph]='filter' 
        [compact]='true|false'
        [(value)]="selectedvalue"
        [disabled]='true|false'
        [maxHeight]="'250px'">
<fdp-option value="xyz">xyzzy</fdp-option>
</fdp-select>
```

**Property Bindings**

btnType: string

The "btnType" property allows the user to set the type of select button from the 3 options available.

glyph: string

The "glyph" property accepts a strings as input, and uses these values to populate the type of icon which is dynamically defined.

compact: string

The "compact" property accepts a boolean as input, property set the select box to compact size.

value: any

The "value" property accepts any data type as input from the <fdp-option> based on the clicked item from the options given.

maxHeight: string

The "maxHeight" property sets the vertical height of the search input component. The size. can be configured according to the user preference.  

This is an optional field. when in default it takes 250px as height.

disabled: boolean

The "disabled" property is an bolean which are used to disable or enable the select dropdown for selection.

If the "disabled" property is set, then the select button and dropdown menu will be disabled by default the select box will be enabled.

Event Bindings

isOpenChangeHandle(isOpen: boolean): void

The "isOpenChangeHandle" event binding emits an event with a Select payload, whenever the user clicks on the select dropwon isopen value is changed to true and reset the value after the option is clicked.
### Related Modules

The following components and/or directives from `@fundamental-ngx/core` will be used:

* [PopoverComponent](https://sap.github.io/fundamental-ngx/popover)

### Additional Notes

---
