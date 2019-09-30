# Button Component

## Summary

Also called Segmented buttons:

This is a composite component consisting of two or more normal buttons logically grouped. For each individual button, the functionality and design are as defined for normal button component.


## Design

```html
 <fdp-buttons-group>
         <fdp-button
                      [fdButtonGroupedClass]=true
                      [btnSize]="size"
                      [btnState]="state" 
                      [options]="options"
                      [compress]="compress"
                      [glyph]="glyph"
                      [disabled]="disabled" 
                      (click)="onBtnClick($event)"
                      [type]="type">Button Content
       </fdp-button>
       <fdp-button
                      [fdButtonGroupedClass]=true
                      [btnSize]="size"
                      [glyph]="glyph"
                      [btnState]="state" 
                      [compress]="compress"
                      (click)="onBtnClick($event)"
                      >Button Content
      </fdp-button>
</fdp-buttons-group>
```

### Property Bindings in ==> button component V1.0
***


Along with the existing options in button component below options will be added in it.

#### `state: is-selected | is-disabled | is-default`
In state user can set the state of the button by default it will be in dafult state

#### `size: small | xtra-small | large`
Button size can be set based on the form where it is placed as small, xtra small and large.

#### `fdButtonGroupedClass: boolean = false;`

if it true then button will act as grouped button
```html
    @HostBinding('class.fd-button--grouped')
    fdButtonGroupedClass: boolean = false;
```

### Property Bindings in ==> Grouped button component V1.0
***


Along with the existing options in button component below options will be added in it.

#### ` fdButtonGroupClass: boolean = true;`
***
 It will be binded with fd-button-group class by default
```html
                 /** @hidden **/
                @HostBinding('class.fd-button-group')
                fdButtonGroupClass: boolean = true;
```
---


### Event Bindings==> button component V1.0
***
```html 
 /**@Hiden**/
onChangeValues(data: any) {
    this.data = data;
    const clickedElement = data.target || data.srcElement;
    const isCertainButtonAlreadyActive = clickedElement.parentElement.querySelector(
      '.is-selected'
    );
    if (isCertainButtonAlreadyActive) {
      isCertainButtonAlreadyActive.classList.remove('is-selected');
      isCertainButtonAlreadyActive.classList.add('is-default');
      clickedElement.classList.remove('is-default');
      clickedElement.classList.add('is-selected');
    }
  }
```
This will fix the grouped button bugs found in fundamental-ngx/core. 
1. On select of another button previous button remains selected.
2. On click, on the screen anywhere the selected button will become unselected.

### Event Bindings==> group button component V1.0
***
Nothing required

---

### Two-Way Bindings

N/A

---

### Content Projection

N/A

---

### Interfaces

---

### Related Modules

The following components and/or directives from `@fundamental-ngx/core` will be used:

* [ButtonGroupModule, ButtonModule](https://sap.github.io/fundamental-ngx/button)

### Additional Notes

---

## Questions
@Frank,@Kevin,

* Can I use the existing fdp-button component to append features of the fd-button-group directive?

@Manju,

 In FRD it is mentioned max 3 buttons can be grouped. Does this mean I need to add any restrictions for the user not to add more than 3 and less than 2? As per my understanding user should have the freedom on number of buttons they want to add in the group. Please do let me know in case my understanding is wrong on this.


@Kit,kenny,

On hover and on select CSS colors for segmented/grouped button will be same as a normal button? if yes, then how I can calculate the values of colors if the grouped buttons are used in the different background color.
For example: on behalf of the bar background color is #323C4C in this case How I have to decide?

 