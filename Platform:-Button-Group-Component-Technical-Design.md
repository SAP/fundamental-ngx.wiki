# Button Group

## Summary

The Button Group component designates a group of buttons to be displayed together as continuous block of elements.

## Example

```html
<fdp-button-group [label]="'Group Label'">
   <fdp-button>Button A</fdp-button>
   <fdp-button>Button B</fdp-button>
   <fdp-button>Button C</fdp-button>
</fdp-button-group>
```

## Property Bindings

### `label:String`

Aria-label for button group.

## Template

```html
<div class="fd-button-group" role="group" [attr.aria-label]="{{label}}">
    <ng-content></ng-content>
</div>
```

## Notes

We may be able to use the Fundamental NGX:Core implementation of [Button Group](https://sap.github.io/fundamental-ngx/#/core/buttonGroup), but we may need to check whether the Core version works with our Platform Button.