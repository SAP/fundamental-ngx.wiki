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
[height]="200px|16rem"
[state]="disabled|warning|valid|invalid|readonly"
[placeholderText]=”Start writing something"
[helpMessage]="This is a sample message"
[growing]="true"
[maxLength]="350"
[rows]="7"
[cols]="25"
[showExceededText]="true"
>
</fdp-textarea>
```

### Property Bindings

#### `type: string`
can be `cozy` or `compact` type of textarea form factors

#### `label: string`

#### `label: string`

#### `label: string`

#### `label: string`
#### `label: string`
#### `label: string`
#### `label: string`