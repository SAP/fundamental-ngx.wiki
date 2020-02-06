This is signature design for button component in Platform library.

### Signature:
**Button component with all attributes and enable mode.**

```html
<fdp-button
        [size]='size' 
        [glyph]='glyph'
        [type]='type'
        (action)='onClicked($event)'
        [options]='options'
        [ng-width]='20rem'
        [disabled]='disabled'>
         buttonlabel
</fdp-button>

```
**Button component with all attributes and disable mode.**

```html
<fdp-button
       [size]='size'
       [glyph]='glyph'
       [type]='type'
       (action)='onClicked($event)'
       [options]='options'
       [disabled]='disabled'>
      buttonlabel
</fdp-button>
```

### Attributes:

* action==>onClicked event
* size==>Holds the value of size - small-28px and normal 36px.
* glyph==>for images
* fdType==> holds 'standard' | 'positive' | 'medium' | 'negative' | 'toolbar' | 'main' | ''
* options==>'light' | 'emphasized' | '';
* disabled==>boolean, if it true then button will be disabled

User can enter
size, id, Onclick events how ever they want

### Comments:
Manav- How do we control the width of buttons? did not see anything in the attributes for that.