
# Link

## Summary

Simple anchor link. See [Fundamental-Styles implementation](https://sap.github.io/fundamental-styles/components/link.html) for reference.

## Example

```html
<fdp-link href="#">Link</fdp-link>
<fdp-link href="#" disabled="true">Disabled Link</fdp-link>
```

## Property Bindings

### `href: String`

Hyper-link reference.

### `disabled: Boolean`

Sets link in "disabled" mode.

## Template
```html
<a class="fd-link" [attr.href]="href" [attr.aria-disabled]="disabled"><ng-content></ng-content></a>
```