### Signature:
**Button component with all attributes and enable mode.**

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

* id==> id of the button is defined
* action==>onClicked event
* compact==>Holds the value of compact or not it is boolean.
* glyph==>for images
* fdType==> holds 'standard' | 'positive' | 'medium' | 'negative' | 'toolbar' | 'main' | ''
* options==>'light' | 'emphasized' | '';

User can enter
size, id, Onclick events how ever they want