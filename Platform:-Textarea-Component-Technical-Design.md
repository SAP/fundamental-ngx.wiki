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
From Kavya-
1. How do we project the content of the textarea? Using `<ng-content>` [does not seem to work properly](https://stackoverflow.com/questions/44409219/ng-content-and-textarea-compatibility-issue). 
2. If `rows`,`cols` and/or `height` is already specified, then using `[growing]="true"` should not have any affect right?
3. Counter implementation, growing functionality, cozy/compact usage all are missing in core currently. Should these features be implemented in core first since they are all Fiori3 requirements?
4. Similarly, help message styling and some other styling in accordance with Fiori3 are currently not reflecting in core either. Should these be directly implemented in fundamental-styles?
5. What is the need of `labelIcon`? It is not present in Fiori3 spec but in our FRD. Even if it is needed, will this be part of Label component of Textarea component?

---

## Comments


**Frank**
  * To your questions:
       1: -> Why do want to project content into text area? its regular input control just like input
       2: My comments later
       3: Counter should not be part of the component, but its shoudl be implemented as part of the hint
       4.5. my comments later 
 
   
   * You are missing two things: Form Field elements that has certain common behavior and component itself. 
   * Just focus on the text area component and here dont reinvent the wheel look at the other implementation how you can improve it. e.g.: primeng , material 

   * The text area should focus on input nothign else:
      - Yes you can have type, but its should be more be `size`
      - No label, labelIcon, is Mandatory, state, showExceededText, ...=>  all this will be part of the form. 
      - Help message again will be part of the form, as part of the hint that you can add, when building a form
      - MaxLen - again you dont need this you build a form control and develop will provide validator, cuz then you will have to handle error messages, translation, etc. 
      - It should not have columns, it will take up full width of its containers, just like other input controls
      - Rows|height - combine together to minRows, 
      - Then when you have this growing, you shoudl specify maxRows how far it can go. 
          -  I like the binding called autosize like material have it. 
     - please dont reinvent the wheel look at the existing implementaions, like primeNG , Material 
     - **showExceededText  **not sure what it is : 
     - When you will have validation rule for the NgControll (NgModel / FormControllDirective), to alert when its larger than XXX chars, what is the point of shownig exeededText ?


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