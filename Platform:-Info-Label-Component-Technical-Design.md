# Info Label

## Summary
The Info Label component is used to highlight the status of an information by coloring the text.

## Example

```html
<!-- Basic statuses -->
<fdp-info-label [type]="'numeric'">Negative Status</fdp-info-label>
<fdp-info-label [type]="'only-icon'">Critical Status</fdp-info-label>
<fdp-info-label [type]="'icon'">Positive Status</fdp-info-label>

<!-- Status with icon -->
<fdp-info-label [gylph]="'thumbs-up-icon'">Positive Status</fdp-info-label>

<!-- Status with predefined colors -->
<fdp-info-label [color]="'1'">Dark Red Status</fdp-info-label>
<fdp-info-label [color]="'2'">Red Status</fdp-info-label>
<fdp-info-label [color]="'3'">Yellow Status</fdp-info-label>

```

## Design

### Property Bindings

#### `status: InfoLabelValue`

Sets status of component. Limited to valid InfoLabelValues. The enclosed string and/or icon will be colored according to the status value. This property cannot be used with the `color` property.

```ts
export type LabelType = 'numeric' | 'only-icon' | 'icon';
```

#### `icon: string`

Icon class string.

#### `color: Info Lable Color`

Sets color of Info Lable text and/or icon. This property cannot be used with the `status` property.

```ts
export type InfoLableColor = 'dark red' | 'red' | 'yellow' | 'green' |
    'blue' | 'teal' | 'purple' | 'pink';
```

### Projected Content

The string content of the InfoLabel component will be displayed.

***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/WIP:-Internationalization-Supporting-in-@fundamental-ngx-platform)


Special Usecase: No
* `fdp-info-label` can be supported normally with i18n marker:
```html
<fdp-info-label i18n="@@critical" [type]="'only-icon'">Critical Status</fdp-info-label>
```

Redesign Required: No

***

# From Sushma
* id, title, width addition is required. as info label will be used on the table as well.
_*reply: id and title paramenter are not requierd to this._
       _width is already 100% it will adapt to the respective parent Width._
* While developing need to consider aria attributes in the template

# From Manju
* Regarding description: The Info Label component is used to highlight the status of a system or a characteristics(state, type, quantity, or condition) of an object or an item.

* Fiori3 guidelines talks about three styles - Color scheme, render mode(loose, numeric), display mode(default, display mode). 
Signature has to have the provision for this.

# From Kavya
* In addition to above comments, also follow the recommendation for defaults: keeping narrow mode as default for numbers, and display mode when used in forms- this can probably be checked and implemented within lib itself.
* Elaborate what values each attribute can take in description. For example, does `[type]` only have 3 values? What do they mean?
_*meaning we support 3 types of info Label ,Numeric,icon with text and icon only._
* What does `icon` do? How is it different from `only-icon`?
_reply: both have diffrent padding style_
* `color` seems confusing, you can use `colorScheme` instead
* are only SAP icons being handled or custom icons are also handled?
_*only Sap Icon are handled._
* is `width` going to take only px, or can it take rem, %,etc? 
_*width is 100% will be taking the parent componet witdth._