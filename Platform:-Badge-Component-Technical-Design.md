# Badge

## Summary

Badges are highlighted text elements which are used to tag or highlight the state of an object.

## Example

```html
<fdp-badge status="default">Label</fdp-badge>
<fdp-badge status="success">Label</fdp-badge>
<fdp-badge status="warning">Label</fdp-badge>
<fdp-badge status="error">Label</fdp-badge>

<fdp-badge isPill="true">Label</fdp-badge>

<fdp-badge isFilled="true">Label</fdp-badge>

<fdp-badge status="success" isPill="true" isFilled="true">Label</span>
```

## Property Bindings

### `status: StatusType`

Sets the color of the label text. Can have status value of 'default', 'success', 'warning' or 'error'.

Default: 'default'

### `isPill: Boolean`

Sets whether to display badge as a 'pill'.

### `isFilled: Boolean`

Sets whether to fill background of badge.

## Types

```ts
type StatusType = 'default' | 'success' | 'warning' | 'error';
```

## Template

```html
<span class="fd-badge" [ngClass]="[
    statusClass,
    isPill ? 'fd-badge--pill': '',
    isFilled ? 'fd-badge--filled': ''
]"><ng-content></ng-content></span>
```

`statusClass` is a CSS class name auto-generated based on value of property `status`.

## References
* [Fundamental Styles: Status Indicator](https://sap.github.io/fundamental-ngx/#/core/alert)

***

## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/WIP:-Supporting-internationalization-and-localization-in-ngx-platform)

Special Usecase: No
* `fdp-badge`'s label can be supported as:
```html
<fdp-badge i18n="@@success" status="success">Label</fdp-badge>
```

Redesign Required: No

***

## Notes:

@Manju/Sushma:
Fiori3 notifications has following types - badge/icon, banner, groups. Need to relook the design