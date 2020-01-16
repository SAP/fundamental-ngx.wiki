# Status Label

## Summary

Status indicators are used to easily highlight the state of an object.

## Example

```html
<fdp-status-label status="default">Default</fdp-status-label>
<fdp-status-label status="success">Success</fdp-status-label>
<fdp-status-label status="warning">Warning</fdp-status-label>
<fdp-status-label status="error">Error</fdp-status-label>

<fdp-status-label statusIcon="available">Available</fdp-status-label>
<fdp-status-label statusIcon="away">Away</fdp-status-label>
<fdp-status-label statusIcon="busy">Busy</fdp-status-label>
<fdp-status-label statusIcon="offline">Appear Offline</fdp-status-label>

<fdp-status-label iconClass="sap-icon--history">History</fdp-status-label>
<fdp-status-label iconClass="my-icon--happy-face">Happy</fdp-status-label>

<fdp-status-label status="default" statusIcon="available">Available</fdp-status-label>
```

## Property Bindings

### `status: StatusType`

Sets the status color of the label text. Can have status value of 'default', 'success', 'warning' or 'error'.

Default: 'default'

### `statusIcon: StatusIconType`

Sets the 'built-in' status icon for indicator label. Can have status icon value of 'available', 'away', 'busy' or 'offline'. This property cannot be used with the `iconClass` property.

### `iconClass: String`

An additional class name which can be added to the label which allows custom icons to be added. This property cannot be used with the `statusIcon` property.


## Types

```ts
type StatusType = 'default' | 'success' | 'warning' | 'error';
```

```ts
type StatusIconType = 'available' | 'away' | 'busy' | 'offline';
```

## Template

```html
<span class="fd-status-label" [ngClass]="[statusClass, statusIconClass, iconClass]"><ng-content></ng-content></span>
```

`statusClass` and `statusIconClass` are CSS class names auto-generated based on values of properties `status` and `statusIcon` respectively.

## References
* [Fundamental Styles: Status Indicator](https://sap.github.io/fundamental-ngx/#/core/alert)