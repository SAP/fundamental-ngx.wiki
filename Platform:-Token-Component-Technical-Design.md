# Token

## Summary

Tokens are small items of information (similar to tags) that serve mainly to visualize previously selected items.

## Example

```html
<fdp-token (close)="onClose()" [compact]="true">Apple</fdp-token>
<fdp-token (close)="onClose()">Banana</fdp-token>
<fdp-token (close)="onClose()">Orange</fdp-token>
```

## Design

### Property Bindings

#### `compact: boolean`

Toggles whether to display Token in "compact" mode.

### Event Bindings

#### `close`

Event emitted on click of Token "close" icon.

### Projected Content

The `fdp-token` accepts any string as its content.