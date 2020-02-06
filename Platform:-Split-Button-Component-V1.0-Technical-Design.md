# Split Button Component

## Summary

* It features a button with a label and an expand icon.
* The label specifies the default action and the expand icon opens a menu that list the available actions.
* The split button provides a quick and compact way for users to initiate a default action, or choose another action. 



## Design

```html
     <fdp-split-button [id]="splitbuttonID"
                       [closeOnEscapeKey]="true|false"
                       [menuTriggerFor]="menuList"
                       [(isOpen)]="true|false"
                       [compact]="true|false"
                       [glyph]="'slim-arrow-down'"// any image icon
                       [disabled]="true|false"// by default false
                       [fdType]="standard|positive|medium|negative"
                       [options]="emphasized|light|default"
                       [mainActionTitle]="title of first button"
                       [secondActionTitle]="title of second button"
                      // [focusTrapped]="true|false"
                     //  [triggers]="['']"
                    //   [closeOnOutsideClick]="true|false"
                       (primaryButtonClicked)="primaryButtonClicked()"
                       (secondryButtonClicked)="secondryButtonClicked()"
                       (isOpenChange)="onPopoverChange()">
 <fdp-split-button
```

### Property Bindings

#### `[id]="splitbuttonID`:String

Id of the split button

#### `[closeOnEscapeKey]="true|false"`:boolean

Popover should close when the escape key is pressed


#### `[compact]="true|false"`:boolean

Is button in compact mode or not.


#### `[compact]="true|false"`:boolean

Is button in compact mode or not.

#### `[glyph]="'slim-arrow-down'"`:string

To place a icon.

#### `[disabled]="true|false"`:boolean
To disable the split button.

#### `[fdType]="standard|positive|medium|negative"`:string
Decides the type of split button. Applys to both first and second button/button with icon.

#### `[options]="emphasized|light|default"`:string
Decides the options for split button. Applys to both first and second button/button with icon.

#### `[mainActionTitle]="title of first button"`:string
Title of the fist button.

#### `[secondActionTitle]="title of second button"`:string
Title of second button
                  
#### `[focusTrapped]="true|false"`:boolean
 Trap focus within the popover element  

#### ` [triggers]="[HTML DOM Events] "`:string
      It Accepts any HTML DOM Events on popover such as click, focus etc

#### `[closeOnOutsideClick]="true|false"`:boolean
Closes Popover on click of outside real-estate.


---

### Event Bindings

#### `(primaryButtonClicked)="primaryButtonClicked()`
Event triggered on click of firt button.

#### `(secondryButtonClicked)="secondryButtonClicked()`
Event triggered on click of second button.

#### `(isOpenChange)="onPopoverChange()`
Event triggered when is open popover changed


---

### Two-Way Bindings

#### `[(isOpen)]="true|false"`:boolean
The popover is open or closed.

---

### Content Projection

N/A

---


### Related Modules


### Additional Notes

---
### Components used in it
* fdp-popover-> to display the popover on click of menu icon
* fdp-menu-> can be used by the customer to insert a list of menu items.

--

## Notes
       


## Questions

Kevin:

I've been working on designing a new Menu system which I feel is more flexible (see [Menu/Menu Trigger](https://github.com/SAP/fundamental-ngx/wiki/Platform:-Menu-Menu-Trigger-Component-Technical-Design) document). Using the new Menu system we would not need to incorporate the Menu and Popover into the Split Button component. Instead we could design the Spit Button as just a button element and add a "trigger" directive to it, which will associate it with an independent Menu component.

Update it that means we don't need to have right?
  [focusTrapped]="true|false"
  [triggers]="['']"
  [closeOnOutsideClick]="true|false"

query: Will a split button exists without menu option? because FRD says both are buttons in split.



## Design with MenuTrigger

```html
<fdp-split-button [menu]="menu" (mainClick)="onMainClick()"></fdp-split-button>
```

Template:
```html
<button (click)="onMainClick()"></button>
<button [menuTriggerFor]="menu"></button>
```