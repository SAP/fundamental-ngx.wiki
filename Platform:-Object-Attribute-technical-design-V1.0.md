# Object Attribute

## Summary
This component displays normal or active text and fires a press event when the user chooses the active text.

## Example

```html
<fdp-object-attribute [active]="true|false'"
                      [textDirection]="ltr|rtl|default"
                      [title]="title"
                      (press)="onpress()">
                       attribute text</fdp-object-attribute>
```

## Design

### Property Bindings

#### `[active]="true|false'":boolean`

Defines Object Attribute text is selectable for the user.
once value of the text property becomes active and acts like a link. 
when we have some text then this property will be set to true.

#### `[textDirection]:Directions`

By default object attributes inherits the text direction from its parent component.
```ts
export type Directions = 'ltr'|'rtl'|'default';
```

#### `color: ObjectStatusColor`

Sets color of ObjectStatus text and/or icon. This property cannot be used with the `status` property.

```ts
export type ObjectStatusColor = 'dark red' | 'red' | 'yellow' | 'green' |
    'blue' | 'teal' | 'purple' | 'pink';
```

### Projected Content

The string content of the ObjectStatus component will be displayed.
