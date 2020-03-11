# Object List Item Component

## Summary
The object list item is mainly used in the master list of apps, where it primarily offers a quick overview of an object within a list. 
 The text sizes are limited (before the text truncates) and object list items usually allow the user to navigate to the details of an object.
 Therefore, the object list item should only contain essential information that is necessary for the user to identify which object to work on first. Long descriptive texts should be avoided.



## Design

```

<fdp-list
    [id]="list Id"
    [headerTitle]="header title"
    [footerText]="footer text"
     --------
    >
    <fdp-object-list-item *ngFor="let item of listItems"
                        [id]="{{item.id}}"
			[title]="{{item.name}}"
                        [titleDirection]="{{item.(ltr|rtl|default)}}"
                        [icon]="{{item.icon}}"
                        [number]="{{item.number}}"
                        [numberStatus]="{{item.(error| information| none| success| warning)}}"
                        [numberTextDirection]="{{item.(ltr|rtl|default)}}"
                        [numberUnit]="{{item.unit}}"
                        [introductionText]=="{{item.introduction}}"
                        [introTextDirection]="{{item.(ltr|rtl|default)}}"
			[type]="{{item.active}}"
			(click)="onitemPress">
                         <fdp-object-attribute [textActive]="{{item.(true|false)}}"....../>
                         <fd-object-status [objectStatus]=“{{item.(critical..)}}” [message]=“{{item.(critical..)}}”>{{item.text}}</fd-object-status> 
                        <fdp-object-marker [marker]="{{item.Flagged}}" [visibleItem]=“{{item.(icons)}}”..../>

                         <ng-content></ng-content>
		</fdp-object-list-item>
</fdp-list>
```

### Property Bindings

#### `id: string` 
id of the object list item it is optional.

#### `title: string` 
 title of the of item

#### `[titleDirection]:Direction` 
 Position text of the item title in below positions.
1. LTR (left-to-right): left-to-right text direction
1. RTL (right-to-left): right-to-left text direction
1. default: the item title inherits the text direction from its parent controller.

```ts
export type Direction = 'ltr'|'rtl'|'default';
```
#### `[number]="{{item.number}}:string"` 
Attribute used to hold item number. displayed on screen unlike id.

#### ` [numberStatus]:Status` 
Defines number and number unit value status.
```ts
export type Status = 'error| information| none| success| warning';
```
#### `[numberTextDirection]:Direction`
 Position text of the item number in below directions.
1. LTR (left-to-right): left-to-right text direction
1. RTL (right-to-left): right-to-left text direction
1. default: the item title inherits the text direction from its parent controller.

```ts
export type Direction = 'ltr'|'rtl'|'default';
```
#### `[numberUnit]="{{item.unit}}"`
     Defines units for the item number.

#### `[introductionText]=="{{item.introduction}}"`
     consists of introductory text for the item.

#### `[introTextDirection]:Directions"`
 Position text of the item introduction in below directions.
1. LTR (left-to-right): left-to-right text direction
1. RTL (right-to-left): right-to-left text direction
1. default: the item title inherits the text direction from its parent controller.

```ts
export type Direction = 'ltr'|'rtl'|'default';
```
#### `[icon]="{{item.icon}}"`
    Icon that identifies the item 

### Event Bindings

#### `(click)="onitemPress"` 
 Fires when item is clicked.

##
Template:

```
<li fd-list-item id="listitem”………………….>
 <ng-content></ng-content>
</li>
```

## 
 
### Two-Way Bindings
N/A
 
### Content Projection
N/A
 
### Interfaces and Types
 
### Related Modules
1. [Object Attribute](https://github.com/SAP/fundamental-ngx/wiki/Platform:-Object-Attribute-technical-design-V1.0)
1. [Object Status](https://github.com/SAP/fundamental-ngx/wiki/Platform:-Object-Status-Component-Technical-Design)
1. [Object Marker](https://github.com/SAP/fundamental-ngx/wiki/Platform:-Object-Marker-Component-V1.0-Technical-Design)
1. [List signature](https://github.com/SAP/fundamental-ngx/wiki/Platform:-List-Component-V1.0-Technical-Design)


### Additional Notes
1. List signature
1. ObjectAttribute
1. ObjectStatus
1. ObjectMarker

Are used along with this component.
##
### Questions:

**Kevin:**
* Remove `titleDirection`, `numberTextDirection`, and `introTextDirection`, 'RTL' should be handled internally by the component, ideally by CSS rules or alternatively using the [RtlService](https://github.com/SAP/fundamental-ngx/blob/master/libs/core/src/lib/utils/services/rtl.service.ts)

