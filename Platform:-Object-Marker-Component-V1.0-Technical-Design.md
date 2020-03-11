# Object Marker

## Summary
     *  This indicates the technical status of an object.
*       It is enabled for the dynamic page layout, snapping header, object page header, upload collection, and object list item.

*       The technical status can be represented as and icon, with an icon and text, or as text only, depending on the screen size. 

* Currently, the following technical statuses can be visualized by the object marker:
1.         Flag
1.         Favorite
1.         Editing Status (Draft, Locked, Unsaved Changes)
1.         The editing status is part of the draft handling concept.


## Example

```html
<fdp-object-marker    [type]="markerType"
                      [visibleMarker]="textOnly|iconOnly|......"
                      (click)="onpress()">
                       {{marker text}}</fdp-object-attribute>
```

## Design

### Property Bindings

#### `[type]="true|false'":boolean`

Defines Object Attribute text is selectable for the user.
once value of the text property becomes active and acts like a link. 

on text presence, active property will be set to true.

#### `[textDirection]: MarkerType `


```ts
export type MarkerType = 'Favorite'|'flagged'|'Locked'|'LockedBy'|'Unsaved'|'UnsavedBy'|'Draft';
```

#### `[title]="attribute title'":string`

### Eventbinding

#### `[click]="onAttributeclick()'"`
Event fired on click of attribute.
