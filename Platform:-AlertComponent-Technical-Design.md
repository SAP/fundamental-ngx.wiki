# Alert Component

**No development needed for platform library. The core library [AlertComponent](https://sap.github.io/fundamental-ngx/alert) fulfills all requirements.**

## Summary

The Alert Component is used to inform the user about select application statuses or events. The application developer will be able to craft their customized message in the alert component and display it as one of five alert types: 'information', 'warning', 'error', 'success', and 'default'. The Alert Component can be configured to be dismissed by user action or after a set duration.

## Design

```html
<fdp-alert
    [type]="'error'"
    [dismissible]=true
    [duration]=5000
    [mousePersist]=true
    [width]="'500px'"
    [fillBackground]=false
    (dismissed)="onDismiss($event)"
>There is an error! <a href="#">Learn more</a></fdp-alert>
```

### Property Bindings

#### `type: AlertType`

The `type` property sets the display style of the alert component. It can be set to 'warning', 'success', 'information', 'error' or 'default'.

Default: 'default'

#### `dismissible: boolean`

The `dismissible` property toggles whether or not the alert can be dismissed by the user. If set to 'true', then the a dismiss icon ('X') will be displayed in the upper corner of the alert box.

Default: true

#### `duration: number`

The `duration` property sets the number of milliseconds to display the alert message. If set to '-1' the alert message is displayed indefinitely.

Default: 10000

#### `mousePersist: boolean`

Setting `mousePersist` to 'true' will delay the close of the alert if the user mouse hovers over the alert box.

Default: false

#### `width: string`

The `width` property sets the width of the alert message. It expects a valid CSS dimension, e.g. `400px`, `20rem`, `50%`;

If `width` is not set the alert message will take up `100%` of the available width, defined by the parent element.

#### `fillBackground: boolean`

Setting the `fillBackground` property to 'true' will change the alert display to a filled background.

Default: false

---

### Event Bindings

#### `dismissed: EventEmitter<void>`

A `dismissed` event will get emitted when the user dismisses the alert or when the alert duration expires.

---

### Two-way Bindings

N/A

---

### Content Projection

Whatever content is added between the start and end `<fd-alert>` tags will be inserted into the body of the alert.

---

### Interfaces & Types

#### AlertType

```ts
export type AlertType = 'warning' | 'success' | 'information' | 'error' | 'default';
```

---

### Methods

#### `open()`

This method displays the alert component.

#### `dismiss()`

This method hides the alert component.

---
***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/WIP:-Supporting-internationalization-and-localization-in-ngx-platform)

Special Usecase: No
*  `fd-alert` message can be supported with simply i18n marker

```html
<fd-alert i18n="@@dismissableAlert" [type]="'warning'">
    A dismissible warning alert.
</fd-alert>
```

Redesign Required: No

Core library's Alert component supports both declarative and imperative approach, so no changes are needed.

***

## Questions

* Does the core AlertComponent meet the needs of the FRD?
* Are there restrictions on the content body of the alert?


@Frank

Can render an alert from the code? Just pasing text adn type? (From Service)

## Comments
@Manju
1) This should be renamed to "Message Strip" as per Fiori.
2) This should be reworked to match Fiori

[As per fiori3 (properties)](https://ux.wdf.sap.corp/fiori-design-web/message-strip/)
Property:showIcon – Allows you to display an icon before the text
Property:customIcon – Allows you to display an icon from the icon library
Property:type – Changes the semantic color and the icon in front of the message strip
Property:text – Adds text to the control
Property:link – Adds a link
Property:showCloseButton – Adds a Close button