# Avatar

## Summary

The Avatar component is a visual representation of a user or object in an application. It can take to form of an image, icon or abbreviated text (usually one or two characters).

## Example

```html
<!-- Image Avatar -->
<fdp-avatar
    [size]="'m'"
    [shape]="'square'"
    [src]="'http://www.example.com/images/my-avatar.jpg'"
    [name]="'Esperanza Flores'"></fdp-avatar>

<!-- Icon Avatar -->
<fdp-avatar
    [size]="'xl'"
    [shape]="'circle'"
    [icon]="sap-icon--cart"
    [name]="'Shopping Cart'"></fdp-avatar>

<!-- Text Avatar -->
<fdp-avatar
    [size]="'s'"
    [name]="'Sally Price'"></fdp-avatar>
```

## Design

### Property Bindings

#### `size: AvatarSize`

Size of the avatar. One of 'xs', 's', 'm', 'l', 'xl'.

```ts
export type AvatarSize = 'xs' | 's' | 'm' | 'l' | 'xl';
```

#### `shape: AvatarShape`

The shape of the avatar element; either 'square' or 'circle'. Default value is 'circle'.

```ts
export type AvatarShape = 'circle' | 'square';
```
#### `name: string`

Name for avatar. The name will be added to the element as an aria-label.

#### `src: string`

If the 'src' property is set, the avatar will be an image avatar and the 'src' property  will be used as the image source.

#### `icon: string`

If the 'icon' property is set, the avatar will be an icon avatar and the 'icon' property will be used as the icon class name.
