# Textarea Component

## Summary
The text area is used to enter multiple lines of text. When empty, it can hold a placeholder similar to an input. You can define the height and width of the text area and also determine specific behavior when handling long texts.

## Design:

```html
<fdp-textarea
[type]="cozy|compact"
[label]="Label for textarea:"
[labelIcon]="icon-name"
[isMandatory]="false"
[placeholderText]="Start writing something"
[state]="disabled|warning|valid|invalid|readonly"
[helpMessage]="This is a sample message"
[growing]="true"
[maxLength]="350"
[rows]="7"
[height]="200px|16rem"
[cols]="25"
[showExceededText]="true"
>
</fdp-textarea>
```

### Property Bindings

#### `type: string`
can be `cozy` or `compact` type of textarea form factors

#### `label: string`
Label is the name of the control. This should not be the same text as placeholder. Part of Label Component.

#### `labelIcon: string`
An icon alongside the label to indicate that inline help is available. Part of Label Component(?).

#### `isMandatory: boolean`
Whether the textarea is required(asterisk) to be filled. Part of Label Component.

#### `placeholderText: string`
The prompt text that is displayed when the input field is empty. 

#### `state: string`
Can be one of `disabled|warning|valid|invalid|readonly`. The `helpMessage` will take the appropriate state's color.

#### `helpMessage: string`
A short message to provide feedback to users.  

#### `growing: boolean`
Whether the textarea should grow dynamically based on the content.

#### `maxLength: string`
The maximum number of characters that can be entered in this textarea.

#### `rows: string`
Specifies the visible number of lines of text.

#### `height: string`
Height of the textarea. If both `rows` and `height` are specified, `height` overrides `rows`.

#### `cols: string`
Specifies the visible width of a text area in characters. 

#### `showExceededText: boolean`

---

### Event Bindings

N/A

---

### Two-Way Bindings

N/A

---

### Content Projection

N/A

---

### Interfaces

N/A

---

### Related Modules

Form, Label

### Additional Notes

Note: Please note that `label`, `labelIcon` and `isMandatory` will be implemented/changed depending on how Label component is implemented.

## Questions

---

## Comments

