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
    [name]="'Sally Price'"
    [color]="'accent1'"></fdp-avatar>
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

#### `color: AvatarColor`

The accent color of text avatar. One of a set of predefined colors. If no color is set, then the color of the avatar will be chosen "randomly".

```ts
export type AvatarColor = 'accent1' | 'accent2' | 'accent3' | 'accent4' |
    'accent5' | 'accent6' | 'accent7' | 'accent8' | 'accent9' | 'accent10';
````

#### `name: string`

Name for avatar. The name will be added to the element as an aria-label.

#### `src: string`

If the 'src' property is set, the avatar will be an image avatar and the 'src' property  will be used as the image source.

#### `icon: string`

If the 'icon' property is set, the avatar will be an icon avatar and the 'icon' property will be used as the icon class name.

***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/Internationalization-Supporting-in-@fundamental-ngx-platform)

Special Usecase: ?
* `name` can be supported with `i18n-name` and string binding with `name="<custom-name>"`

Redesign Required: ?

For text type avatar, how to convert name into localized initials? Where does this happen, in the library itself? Does implementation logic only take first character from the two words and make it initials? Does this constitute an initial in every language?

***

### Notes

* If the avatar is a text type avatar, the component needs to create a one or two character abbreviation of the 'name' property. Usually take the first initials of the first and last name.
* If the avatar is a text type avatar and there is no 'color' specified, the component needs to choose a color based on the 'name' property via some algorithm. Which ever algorithm is chosen, it needs to be consistent such that the same 'name' value results in the same color choice.

## Notes
@Manju
1) As per Fiori3, avatar(icon type) should have an action.

The user can add an action to the avatar by using the inherent `(click)` binding, no added function is necessary.
```
<fdp-avatar
    [size]="'xl'"
    [shape]="'circle'"
    [icon]="sap-icon--cart"
    [name]="'Shopping Cart'"
    (click)="myAction()"></fdp-avatar>
```

- Fiori design says initials can have 3 characters as well. How will this be handled?
- It also seems like order matters wrt initials. 
`The initials stand for the first name(s) and last name(s) of a person – for example, JD for Jane Doe, or MvV for Marjolein van Veen. Which name comes first depends on the language-specific settings.`